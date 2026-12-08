# 01 - 瓶颈分析与目标架构设计

## 一、原有方案 60 秒/张的耗时拆解

在“打开 `.dsn` → 导出 BOM → 外部比对生成 Tcl → 放进 OrCAD 执行 → 再导出验证”的多段链路中，主要耗时集中在以下三部分：

1. **进程与文件启停开销（占比最大）**
   - 每次重开 `capture.exe` 都需要经历初始化 MFC 框架、校验 Cadence License、加载默认扩展与 `capAutoLoad` 脚本、建立 CIS 数据库上下文。
   - 同一份 `.dsn` 在“导 BOM”和“执行刷新/验证”阶段被反复打开和扫描 2~3 次。
2. **GUI 层 BOM 导出与 CIS/UI 开销**
   - 通过菜单或 UI 流程导出 BOM 会触发界面/报表渲染、CIS/ODBC 状态检查以及中间文件落盘。
3. **低效 Tcl 回写模式**
   - 若生成的 Tcl 是“按位号逐条查找器件再改属性”（复杂度接近 $O(N \times M)$），或每改一条就触发图形页签重绘、Undo 栈记录、Constraint Manager 实时审计，数百个器件就会耗费十到几十秒。

---

## 二、推荐目标架构：单进程常驻分批 + 纯 `DboSession` 内存一次走完

针对 **OrCAD 17.4、无层次化（扁平原理图）、单图 ~300 器件、仅改 3 个字段、规模 200 → 2000 个** 的场景，最优的稳妥架构是：**单进程常驻分批**，彻底取消“逐文件重开 OrCAD”、“导出 BOM 文件”、“生成零散 Tcl 语句”以及“二次导 BOM 验证”。

### 1. Python 预处理与分批调度（2000 个总表只需数秒）

1. **生产 BOM 预处理**：Python 读取生产 BOM（Excel/CSV），清洗字段（去除首尾空白、统一位号大小写/格式），为每张 `.dsn` 生成极简查找表（TSV 格式：`RefDes \t Value \t Description \t PartNumber`）。
2. **安全拷贝隔离**：**严禁原地覆盖原始 `.dsn`**，由 Python 统一拷贝到独立输出目录，OrCAD 仅修改副本。
3. **批次切片**：将 2000 个 `.dsn` 按 **每批 50 ~ 100 个** 切分为批次清单（`batch_001.tsv`、`batch_002.tsv` ...）。
   - *为什么要每 50~100 个重启一次 `capture.exe`，而不是单进程一次跑完 2000 个？*
     OrCAD 17.4 底层 C++ 内存池连续开关几百份设计时，工作集和堆碎片可能持续增长或偶发异常；每 50~100 个重启一次，启动开销均摊到每张图仅 **0.2 ~ 0.3 秒**，同时天然支持**异常隔离、超时强杀与断点续传**。

### 2. OrCAD 17.4 `capAutoLoad` 极薄入口（不影响日常手动绘图）

在 `<OrCAD 17.4 安装目录>\tools\capture\tclscripts\capAutoLoad\` 中放置一个极简入口 `.tcl` 脚本：

- 启动时检查约定的环境变量（例如 `ORCAD_BATCH_MANIFEST`）。
- **未设置环境变量**：什么都不做，工程师平时手动打开 OrCAD 17.4 完全无感。
- **已设置环境变量**：通过 Tcl `after` 延迟/空闲回调触发批处理主循环（**关键坑点**：`capAutoLoad` 加载时机早于 Session 就绪，严禁在顶层同步直接调用 `DboSession`），跑完当前批次 50~100 个 `.dsn` 后自动执行 `exit` 退出。

### 3. 单张 `.dsn` 的极速内存闭环（0 图形渲染、0 弹窗）

1. 批处理启动时读取本批清单，处理单个 `.dsn` 前将其对应的 BOM TSV 读入 Tcl 内存字典（`dict`）。
2. 使用 `$lSession GetDesignAndSchematics $lPathCStr $lStatus` 直接加载数据库，**不打开任何原理图 Page 图形窗口**，也不触发 CIS UI 交互弹窗。
3. 由于无层次化，直接单层遍历 `Design -> Schematic -> Page -> PartInst`（300 器件仅需几十毫秒）：
   - 读取 `Part Reference`、当前 `Value`、`Description`（按实际属性名）、`Part Number`；
   - 在内存字典中 $O(1)$ 查找对应位号并实时比对；
   - **仅对有差异的字段**调用 `SetEffectivePropStringValue` 写入新值；
   - 写入后立即在内存中调用 `GetEffectivePropStringValue` 回读核对，完成单字段级验证；
   - **0 差异快速跳过**：若整张图 `changedCount == 0`，直接跳过 `SaveDesign` 并卸载（单图耗时 < 0.3 秒）。
4. 若存在修改，执行 `$lSession MarkAllLibForSave $lDesign` 与 `$lSession SaveDesign $lDesign`。
5. 无论是否保存，结束时必须执行 `$lSession RemoveDesign $lDesign`、释放所有迭代器（`delete_*Iter`）、释放状态对象并调用 `DboTclHelper_sReleaseAllCreatedPtrs`。
6. 每完成 1 个 `.dsn` 立即 `flush` 一行结构化心跳日志（状态 `OK/SKIP/ERROR`、修改数、回读校验失败数、BOM 与原理图位号差异），供 Python 实时监控。

### 4. Python 看门狗与断点续传

- Python 调度器顺序拉起每个批次的 `capture.exe`，持续监听心跳日志。
- 若超过预设超时（例如 30 秒没有任何新心跳写入），判定当前 `.dsn` 卡死（如异常弹窗或坏文件），自动强杀 `capture.exe`、记录异常文件，并从下一个 `.dsn` 自动续跑。

---

## 三、可选扩展（单进程跑稳后再考虑）

1. **多进程并发（2 ~ 4 路 Worker）**：在单进程验证稳定后，可用 Python 并发启动 2~4 个隔离环境变量与临时目录的 `capture.exe` 实例，将 2000 张总耗时进一步压至 **15 ~ 25 分钟**（需先实测确认公司 Cadence 浮动 License 在同机同用户多开时的占用策略）。
2. **只读解析预过滤**：`.dsn` 底层为微软复合文档（OLE2 / CFBF）格式。若批量中大量原理图实际上与生产 BOM 完全无差异，可先用只读解析器毫秒级扫描属性做预过滤，仅把存在差异的 `.dsn` 送入 OrCAD 刷新。
   - **安全红线**：外部二进制解析**只能用于只读对比，严禁直接修改 `.dsn` 二进制写回**！不同版本的 Cache、Occurrence 索引与偏移表差异极大，直接改二进制极易导致原理图静默损坏或出网表异常，写回必须通过官方 `Dbo` API 完成。

---

## 四、OrCAD 17.4 + 绑定 CIS 场景的 4 个必踩边界

1. **CIS 数据库一致性边界**
   - 纯 `Dbo` 底层写属性不会自动连接 CIS ODBC 查库（这也是速度极快的原因）。
   - 若生产 BOM 的 `Value`、`描述`、`Part Number` 与 CIS 库一致，写完后在 CIS `Part Manager` 中刷新一般可直接通过；若更换了 `Part Number` 且 CIS 库中对应的 `PCB Footprint`、`Manufacturer` 等关联字段也发生了变化，仅刷这 3 个字段会导致后续在 CIS `Part Manager` 中看到关联属性不一致提示（如仅用于出 BOM/生产一致可忽略；若要求 CIS 全绿灯，需把关联字段一并纳入刷新清单）。
2. **中文“描述”字段编码对齐（Windows 17.4 高频坑）**
   - 中文 Windows 下 OrCAD 17.4 内部通常走系统 ANSI 编码（`cp936` / GBK）。Python 导出给 Tcl 读取的 TSV 文件编码应与 Tcl 的 `fconfigure $fh -encoding cp936` 保持一致，避免刷完后中文描述出现乱码。
3. **新增属性可见性与多子单元器件（`U1A` / `U1B`）**
   - 若原理图器件原本缺失 `Description` 或 `Part Number` 属性，首次通过 `SetEffectivePropStringValue` 写入后，务必在 PoC 阶段打开原理图核查新属性是否保持默认隐藏，避免图纸上出现大面积可见文字遮挡。
   - 多 Part 封装器件（如双运放 `U1A`、`U1B`）遍历 `PartInst` 时需确认 `Part Reference` 返回值格式，保证同一物理器件的各子单元均能正确匹配并同步。
4. **全量前抽样交叉复核**
   - 尽管 `Dbo` 写入后已在内存回读校验，全量跑完 200/2000 张后，仍建议随机抽取 10~20 个 `.dsn` 副本，用原有标准 BOM 导出流程做一次交叉比对，确认 100% 吻合后再正式交付。
