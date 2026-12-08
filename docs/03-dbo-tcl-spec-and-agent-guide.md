# 03 - `DboSession` Tcl 规范与 AI Agent 协作指南

## 一、为什么部分模型/Agent 会误判“DBO 方案不可行”？

在与其他大模型或编码 Agent（如讨论中提到的 `gpt6-luna`）协作时，对方否定该方案往往源于以下 3 个误区：

1. **混淆了“纯无头 CLI”与“单进程常驻 `capture.exe`”**
   - OrCAD Capture 17.4 确实依赖其 MFC 应用框架，不能脱离 `capture.exe` 当作纯命令行工具运行；
   - 但这**不等于必须每张图重启一次软件**。完全可以拉起 1 个 `capture.exe` 进程，在内部用 Tcl 循环连续加载、修改、保存、卸载 50~100 个 `.dsn` 后再退出。
2. **默认只熟悉 UI 宏或 `GetActiveDesign`**
   - 许多通用代码模型只见过录制 UI 操作（`MenuCommand`）或操作当前已打开文档的 `GetActiveDesign` 示例，不了解 OrCAD 安装包自带的 `DboSession` 生命周期接口（`GetDesignAndSchematics`、`MarkAllLibForSave`、`SaveDesign`、`RemoveDesign`）。
3. **对边界坑点的保守拒答**
   - 模型担心 `capAutoLoad` 加载过早导致 Session 未就绪、纯后台 `SaveDesign` 落盘条件、Windows 中文编码或 CIS 关联问题，因此干脆给出“做不到”的保守结论。

---

## 二、关于 `OrCAD_Capture_TclTk_Extensions.pdf` 的获取与 AI 阅读评估

### 1. PDF 能否从公网下载？

**不能指望公网直链下载。** `OrCAD_Capture_TclTk_Extensions.pdf` 属于 Cadence 商业软件随包闭源文档，未在公网开放免登录 PDF 下载，FlowCAD / EMA 等代理商文档也均指向本地安装目录。

最直接的获取方式是从装有 OrCAD 17.4 的机器本地拷贝：
- 官方手册路径：`<OrCAD 17.4 安装目录>\tools\capture\tclscripts\OrCAD_Capture_TclTk_Extensions.pdf`
- 同时建议一并查看同目录下的官方 `.tcl` 示例脚本，往往比纯 PDF 更直观。

### 2. 评估：直接把 PDF 喂给 Agent，它能看懂吗？

| 喂给 Agent 的方式 | 预期效果 | 原因分析 |
|---|---|---|
| **直接扔几百页原版 PDF** | **大概率看不懂或继续拒答** | 90% 内容与本次任务无关（画线、网表、Tk GUI、层次化等）；SWIG/C++ 函数签名表格在 PDF 提取文本时容易错行；模型在已有拒答惯性下容易继续找借口否定 |
| **精炼成 `< 200` 行的 `.md` 规范 + 2 文件 PoC** | **配合实机验证时成功率很高** | 仅提取本次所需的 ~15 个 `Dbo` 接口与明确闭环模板，消除参数猜测空间；把抽象争论变成“先改 2 个副本验证”的可执行验收任务 |

> **关键前提**：无论哪家模型，如果只能纯盲写而无法在 OrCAD 17.4 环境运行看日志，都极易在 `DboTclHelper_sMakeCString`、`capAutoLoad` 回调时机或 `cp936` 编码细节上卡住；**必须让它先走通本地实机 PoC 闭环**。

---

## 三、OrCAD 17.4 单图核心 Tcl 参考骨架

以下为单个 `.dsn` 在常驻 `capture.exe` 内完成“打开 → 遍历对比 → 仅写差异 → 原地回读校验 → 保存 → 卸载清理”的核心结构（实际属性名如 `Description`、`Part Number` 须以工程原理图实测字段名为准）：

```tcl
proc process_single_dsn {dsnPath bomDictVar logFh} {
    upvar 1 $bomDictVar bomDict
    set lSession $::DboSession_s_pDboSession
    DboSession -this $lSession
    set lStatus [DboState]
    set lNullObj NULL

    set lPathCStr [DboTclHelper_sMakeCString $dsnPath]
    set lDesign [$lSession GetDesignAndSchematics $lPathCStr $lStatus]
    if {$lDesign == $lNullObj} {
        puts $logFh "ERROR\t$dsnPath\tOpenFailed"
        flush $logFh
        $lStatus -delete
        return
    }

    set changedCount 0
    set verifyFail 0
    set lPropRef  [DboTclHelper_sMakeCString "Part Reference"]
    set lPropVal  [DboTclHelper_sMakeCString "Value"]
    set lPropDesc [DboTclHelper_sMakeCString "Description"]    ;# 按实际属性名调整
    set lPropPN   [DboTclHelper_sMakeCString "Part Number"]    ;# 按实际属性名调整
    set lBufCStr  [DboTclHelper_sMakeCString ""]

    set lSchIter [$lDesign NewViewsIter $lStatus $::IterDefs_SCHEMATICS]
    set lSch [$lSchIter NextView $lStatus]
    while {$lSch != $lNullObj} {
        set lSch [DboViewToDboSchematic $lSch]
        set lPageIter [$lSch NewPagesIter $lStatus]
        set lPage [$lPageIter NextPage $lStatus]
        while {$lPage != $lNullObj} {
            set lInstIter [$lPage NewPartInstsIter $lStatus]
            set lInst [$lInstIter NextPartInst $lStatus]
            while {$lInst != $lNullObj} {
                $lInst GetEffectivePropStringValue $lPropRef $lBufCStr
                set refDes [DboTclHelper_sGetConstCharPtr $lBufCStr]

                if {[dict exists $bomDict $refDes]} {
                    lassign [dict get $bomDict $refDes] tgtVal tgtDesc tgtPN

                    foreach {propCStr tgtStr} [list $lPropVal $tgtVal $lPropDesc $tgtDesc $lPropPN $tgtPN] {
                        $lInst GetEffectivePropStringValue $propCStr $lBufCStr
                        set curStr [DboTclHelper_sGetConstCharPtr $lBufCStr]
                        if {$curStr ne $tgtStr} {
                            set lNewCStr [DboTclHelper_sMakeCString $tgtStr]
                            $lInst SetEffectivePropStringValue $propCStr $lNewCStr
                            incr changedCount

                            # 原地回读校验
                            $lInst GetEffectivePropStringValue $propCStr $lBufCStr
                            if {[DboTclHelper_sGetConstCharPtr $lBufCStr] ne $tgtStr} {
                                incr verifyFail
                            }
                        }
                    }
                }
                set lInst [$lInstIter NextPartInst $lStatus]
            }
            delete_DboPagePartInstsIter $lInstIter
            set lPage [$lPageIter NextPage $lStatus]
        }
        delete_DboSchematicPagesIter $lPageIter
        set lSch [$lSchIter NextView $lStatus]
    }
    delete_DboLibViewsIter $lSchIter

    if {$changedCount > 0} {
        $lSession MarkAllLibForSave $lDesign
        $lSession SaveDesign $lDesign
    }
    $lSession RemoveDesign $lDesign
    $lStatus -delete
    DboTclHelper_sReleaseAllCreatedPtrs

    puts $logFh "OK\t$dsnPath\tchanged=$changedCount\tverifyFail=$verifyFail"
    flush $logFh
}
```

---

## 四、可直接发送给目标模型/Agent 的工程指令模板

遇到拒绝执行或坚持“必须逐个重开软件”的 Agent 时，可直接复制以下规格说明发给它，先通过 **2 个 `.dsn` 副本的最小 PoC** 再进入全量开发：

```markdown
先纠正一个架构理解，请不要再以“OrCAD 不能无头运行 / 必须逐个重开软件导 BOM”为由否定方案。我要的不是脱离 capture.exe 的无头工具，而是：

【目标方案：单进程常驻分批 + OrCAD 17.4 底层 DboSession Tcl 内存一次走完】
- 环境与对象：OrCAD Capture 17.4，扁平原理图（无层次化），绑定 CIS，单图约 300 器件，仅刷新 3 个属性（Value、描述、Part Number），批量规模 200 → 2000 个 .dsn。
- 核心改造：不再每个 .dsn 重开 OrCAD，不再走 GUI 导出 BOM，不再生成零散 Tcl 文件，也不再二次导 BOM 验证。改为：
  1. Python 外部预处理生产 BOM 为轻量 TSV（位号 → Value / 描述 / Part Number），把 .dsn 复制到独立输出目录（绝不覆盖源文件），按每批 50~100 个切分批次清单。
  2. 单进程顺序拉起 1 个 capture.exe 处理整批（50~100 个 .dsn），跑完该批后自动退出，再起下一批（兼顾速度、内存回收与断点续传）。
  3. 在 capture.exe 进程内通过底层 DboSession API 完成单个 .dsn 的“打开 → 内存遍历与生产 BOM 对比 → 仅写差异项 → 内存回读校验 → 有改动才保存 → 卸载释放内存 → 写心跳日志”。

【请按以下 2 步推进，先验证再写全套代码】

### 第 1 步：核查本机 17.4 API 并做 2 个 .dsn 副本的最小 PoC 验证
1. 先查阅本机 Cadence 安装目录下的官方手册与自带脚本确认精确 API 签名：
   - %CDSROOT%\tools\capture\tclscripts\OrCAD_Capture_TclTk_Extensions.pdf
   - %CDSROOT%\tools\capture\tclscripts\ 下的官方示例脚本
   重点确认以下接口在 17.4 中的可用性与参数：
   - 会话对象：$::DboSession_s_pDboSession（注意：不要 delete 全局 Session）
   - 生命周期：$lSession GetDesignAndSchematics、$lSession MarkAllLibForSave、$lSession SaveDesign、$lSession RemoveDesign、DboTclHelper_sReleaseAllCreatedPtrs
   - 遍历与读写：NewViewsIter ($::IterDefs_SCHEMATICS)、DboViewToDboSchematic、NewPagesIter、NewPartInstsIter、GetEffectivePropStringValue、SetEffectivePropStringValue（以及对应 delete_*Iter 释放迭代器）
2. 在已打开的 OrCAD 17.4 Command Window 里 source 一个最小 PoC 脚本，连续处理 2 个测试 .dsn 副本：
   - 仅修改其中 1~2 个器件的 Value、描述字段、Part Number（精确属性名先从测试图读取确认）；
   - 修改后立即 GetEffectivePropStringValue 回读核对，并记录单图耗时；
   - 保存并 RemoveDesign 卸载后，再用 OrCAD UI 手动打开这 2 个副本复查：
     (a) 3 个属性是否已真实落盘；
     (b) 中文“描述”是否乱码（Windows 17.4 重点检查 cp936/GBK 编码）；
     (c) 原本缺失该属性的器件写入后是否保持隐藏（未撑满原理图）；
     (d) 多子单元器件（如 U1A/U1B）的位号匹配与写入是否正确；
     (e) 绑定 CIS 情况下修改这 3 个字段是否会触发异常弹窗或破坏原理图。

### 第 2 步：PoC 验收通过后，实现完整单进程常驻批处理架构
1. 自动触发入口：
   - 在 tools\capture\tclscripts\capAutoLoad\ 放极薄入口脚本，仅当环境变量（如 ORCAD_BATCH_MANIFEST）存在时才启动批处理，平时手动打开 OrCAD 完全无影响；
   - 关键坑点：capAutoLoad 加载时机较早，不能在顶层同步直接调 DboSession，必须使用 after 延迟/空闲回调等待 Session 初始化完成后再开始批处理循环。
2. 内存单次遍历逻辑：
   - 启动批处理前一次性读取该批任务清单，每个 .dsn 读入对应的 BOM TSV 到 Tcl dict；
   - 扫描全图 PartInst 一遍，只对与生产 BOM 有差异的属性写入；若整张图 0 差异则跳过 SaveDesign 直接 RemoveDesign；
   - 每个 .dsn 处理完立即 flush 一行结构化日志（OK/SKIP/ERROR、修改数、回读校验失败数、BOM/原理图位号差异），供 Python 监控心跳。
3. Python 调度与容错（面向 2000 个文件）：
   - 单进程按 50~100 个/批顺序执行；
   - 监控心跳日志，若超过设定超时（如 30 秒无新进度）自动强杀当前 capture.exe、标记异常 .dsn、从下一个文件断点续传；
   - 跑完汇总全量报告，并支持随机抽样复核。

【兜底退路（防止走回老路）】
如果在第 1 步 PoC 实测中，发现本机 17.4 特定 Hotfix 下纯后台 GetDesignAndSchematics + SaveDesign 存在不落盘或某属性不生效的问题，绝不要退回“每文件重开 OrCAD / 导 BOM”的老方案，而是直接在同一个常驻 capture.exe 进程内改用 Open/Close 打开设计（不打开 Page 图形页签），中间依然用 Dbo 内存单次遍历对比、改属性、回读校验后保存关闭。

现在请先执行第 1 步：核对本机 17.4 的 Tcl API，并给我写出可直接放进 OrCAD Command Window 运行的最小 PoC 脚本。
```

---

## 五、“1 分钟试金石”验收标准

把精炼文档和上述指令交给目标 Agent 后，按以下标准快速判断是否可继续托付：

- **通过标准**：能写出规范的 `DboTclHelper_sMakeCString` + `GetDesignAndSchematics` + `SetEffectivePropStringValue` + `SaveDesign` + `RemoveDesign` 闭环 PoC 脚本；在 17.4 Command Window 实测连续改 2 个 `.dsn` 副本后，单图耗时数秒内，手动打开 2 个副本看到 3 个字段落盘生效、中文不乱码、图纸未多出意外可见文字。
- **淘汰标准**：给了明确 `.md` 文档后仍坚持“必须每张图重启 OrCAD / 必须先导出 BOM”，或反复编造不存在的 Tcl 命令与参数 → 应直接更换执行方案或模型，避免继续空耗时间。
