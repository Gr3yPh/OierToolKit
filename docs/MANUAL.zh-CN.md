# OierToolKit 中文开发手册

> 面向"想自己接手、自己改"的开发者。
> 读完之后你应该能回答三个问题：**这份代码怎么跑起来的**、**数据存在哪里**、**要加一个功能应该动哪个文件**。

- 代码版本：`v2.13.7`（`main.go` 里的 `otkVersion`）
- Go module：`github.com/Gr3yPh/OierToolKit/v2`
- Go 版本要求：`go 1.26.3`
- 许可：GPLv3+

---

## 目录

1. [这是什么项目](#1-这是什么项目)
2. [整体架构：一份二进制，两种形态](#2-整体架构一份二进制两种形态)
3. [本地开发：编译、运行、测试](#3-本地开发编译运行测试)
4. [代码地图：每个文件负责什么](#4-代码地图每个文件负责什么)
5. [启动流程逐行拆解](#5-启动流程逐行拆解)
6. [磁盘布局：数据到底存在哪](#6-磁盘布局数据到底存在哪)
7. [配置系统（ini）](#7-配置系统ini)
8. [项目模型](#8-项目模型)
9. [样例系统](#9-样例系统)
10. [编译系统](#10-编译系统)
11. [评测引擎（核心）](#11-评测引擎核心)
12. [特殊判题 SPJ](#12-特殊判题-spj)
13. [评测历史](#13-评测历史)
14. [对拍（stress）](#14-对拍stress)
15. [源码静态检查](#15-源码静态检查)
16. [远端 OJ 协议（API）](#16-远端-oj-协议api)
17. [模拟赛系统](#17-模拟赛系统)
18. [三种 zip 打包格式](#18-三种-zip-打包格式)
19. [图形界面（GUI）架构](#19-图形界面gui架构)
20. [国际化（i18n）](#20-国际化i18n)
21. [更新、安装与发布](#21-更新安装与发布)
22. [平台相关代码](#22-平台相关代码)
23. [测试地图](#23-测试地图)
24. [二次开发指南：常见改动怎么做](#24-二次开发指南常见改动怎么做)
25. [已知问题与坑（已核对代码）](#25-已知问题与坑已核对代码)
26. [术语表](#26-术语表)

---

## 1. 这是什么项目

OierToolKit（命令名 `otk`）是一个给信息学竞赛选手（OIer）用的**本地工具链**，主要做四件事：

| 能力 | 说明 | 主要代码 |
|---|---|---|
| 本地评测 | 用 `g++` 编译 `xxx.cpp`，对项目里的 `.in/.out` 样例逐点跑，判定 AC/WA/TLE/MLE/RE | `judge.go`、`measure*.go`、`checker.go` |
| 项目管理 | 项目可在任意目录，登记进"项目库"，支持分组、搜索、改名、打包 | `project.go`、`registry.go`、`gui_groups.go` |
| 对拍 | `gen.cpp` 造数据 + `brute.cpp` 出标准答案，和正解逐轮比对，存反例 | `stress.go` |
| 模拟赛 | 整场比赛（多题 × 多选手）并发评测、subtask 给分、出榜单 | `contest*.go` |

外加两个"面向外部世界"的能力：

- **远端 OJ 互操作**：按 `otk-remote` 协议从 OJ 拉题、提交、轮询结果（`remote.go` + `PROTOCOL.md`）。
- **图形界面**：基于 Fyne 的桌面 GUI，和 CLI 共用同一套引擎函数（`gui*.go`）。

设计上有一条贯穿始终的原则：**GUI 只是 CLI 的一层外壳**。所有真正干活的东西（编译、评测、对拍、提交、比赛评分）都是普通函数，签名里带 `emit`/`stopped` 回调，CLI 和 GUI 各自把回调接成自己的输出方式。所以"某个功能 GUI 有、CLI 没有"通常只是没接 UI，不是逻辑缺失。

---

## 2. 整体架构：一份二进制，两种形态

```
                    ┌───────────────────────────────┐
                    │        main() / cmdGui()      │
                    └───────────────┬───────────────┘
            按可执行文件名分流        │
        ┌───────────────────────────┴───────────────────────────┐
        │                                                       │
   otk / otk.exe                                          otk-gui / otk-gui.exe
   （命令行入口）                                           （图形入口）
        │                                                       │
   cmdXxx(args) 系列                                     guiApp.build() 系列
        │                                                       │
        └──────────────┬────────────────────────────────────────┘
                       │  共用引擎（纯函数，不打印、不退出）
        ┌──────────────┴────────────────────────────────────────┐
        │ initProjectAtWith / syncSamples / compileProjectStopped│
        │ evalSamples / runMeasuredStopped / runStress           │
        │ cloneProblem / submitSolution                          │
        │ importContest / judgeContest / buildRanking            │
        └───────────────────────────────────────────────────────┘
                       │
        ┌──────────────┴────────────────────────────────────────┐
        │ 落盘：~/.otkprofile（全局） + 项目目录/.otk（项目级）    │
        │ 外部进程：g++ / gcc / gdb / checker / 选手程序          │
        └───────────────────────────────────────────────────────┘
```

关键点：

- **同一份源码编出两个二进制**。`otk` 是 console 子系统（能敲命令），`otk-gui` 是 windows 子系统（双击不弹黑框）。子系统在链接期决定（`-H windowsgui`），所以 Windows 发行包里是两份 exe；Linux/macOS 只是把同一份二进制复制一份改名。
- **运行模式由 `os.Args[0]` 的文件名决定**，不是由参数决定（`mode.go` 的 `isGuiBinary()`）。所以你把 `otk` 重命名成 `otk-gui` 也会进 GUI。
- **CLI 的辅助函数有两种风格**：
  - `fatal(...)` / `otkExit(n)`：打印错误并退出，只给 CLI 用；
  - 返回 `error` 的 `xxxStopped(...)` / `xxxDo(...)`：给 GUI 和需要自己处理失败的场景用。
  改代码时不要在新写的"引擎函数"里调用 `fatal`，否则 GUI 会被直接杀掉。

---

## 3. 本地开发：编译、运行、测试

### 3.1 依赖

- Go 1.26+（`go.mod` 写的是 `1.26.3`）
- `g++`（评测必须；`gcc` 可选，用于 C 语言题）
- 编译 GUI 需要 cgo 与图形库：
  - Linux：`gcc libgl1-mesa-dev libxcursor-dev libxrandr-dev libxinerama-dev libxi-dev libxxf86vm-dev libxkbcommon-dev xorg-dev libwayland-dev`
  - macOS：Xcode Command Line Tools
  - Windows：MinGW-w64（发行流程用 GitHub Actions 的 runner 自带环境）

### 3.2 编译

```bash
# 纯 CLI（仍会链接 Fyne，因为同一份源码包含 GUI）
go build -o otk .

# 想要 otk-gui 入口，就复制一份改名
cp otk otk-gui
```

发行时的实际命令（见 `.github/workflows/release.yml`）：

```bash
# Linux / macOS
go build -ldflags="-s -w -X main.otkVersion=v2.13.7" -o otk .
cp otk otk-gui

# Windows：必须编两次
go build -ldflags="-s -w -H windowsgui -X main.otkVersion=v2.13.7" -o otk-gui.exe .
go build -ldflags="-s -w -X main.otkVersion=v2.13.7" -o otk.exe .
```

`-X main.otkVersion=...` 能生效，是因为 `otkVersion` 声明成 `var` 而不是 `const`。

### 3.3 测试

```bash
go test ./...        # 全部测试
go test -run TestJudge ./...   # 只跑某个
```

测试都是"逻辑级"的（配置解析、zip 往返、榜单排序、判定规则、i18n 词条完整性等），不依赖真实 GPU/窗口，但**会**依赖 `g++` 的一部分测试（如 SPJ、评测相关）在没装编译器的机器上会失败——这是环境问题，不是代码问题。

### 3.4 常用自检

```bash
otk doctor      # 打印终端/编码/ANSI 诊断
otk version
otk help
```

---

## 4. 代码地图：每个文件负责什么

### 4.1 入口与命令分发

| 文件 | 职责 |
|---|---|
| `main.go` | `main()`、`cmdAlias` 别名表、颜色初始化、`baseDir` 初始化、`printUsage`（中英双语）、`cmdCd`/`cmdShow`/`fatal` |
| `mode.go` | `isGuiBinary()`：靠可执行文件名区分 CLI/GUI |
| `completion.go` | `otk completion bash/zsh/powershell` 的补全脚本（内嵌字符串常量） |
| `doctor.go` | 终端诊断输出 |
| `wizard.go` | 交互式新手向导（在临时目录里跑一遍 init→refresh→judge） |

### 4.2 项目与配置

| 文件 | 职责 |
|---|---|
| `project.go` | `project` 结构、`findProject()`（向上找 `.otk/config`）、`cmdInit`、`initProjectAtWith`、ini 读写（`parseIni`/`iniText`/`readIni`/`writeIni`）、`cmdStatus` |
| `registry.go` | 项目库（`~/.otkprofile/registry`）读写、`otk ls`/`search`/`rm`、`removeOTKData` |
| `config.go` | `otk config` 全部子命令、全局/项目配置项校验与写回、`showConfig` |
| `config_zip.go` | `otk config export/import`：配置打包成 zip 并按 key 合并 |
| `template.go` | 内置 5 个模板、自定义模板（`template.json`）、`templateFromProject`、`applyTemplateExtras` |
| `gui_groups.go` | 项目分组（分组名列表存在全局配置 `gui_project_groups`，用 `\|` 分隔） |

### 4.3 样例、编译、评测

| 文件 | 职责 |
|---|---|
| `sample.go` | 样例索引 `.otk/samples`、`syncSamples`（`.in` + `.out`/`.ans` 配对）、`readSample`/`writeSample`/`deleteSample` |
| `judge.go` | **评测主流程**：`cmdJudge`、`evalSamples`（并发）、`runJudgePoint`（判定）、`compileArgs`、`compileProjectStopped`、`normalizeOutput`、`printJudgePoint`、`cmdRun`/`cmdDebug`/`cmdEdit` |
| `measure.go` | `runMeasuredStopped`：跑一个测试点，测墙钟时间/峰值内存、施加内存硬限制、支持文件读写模式、支持中途停止 |
| `measure_linux.go` | Linux 下用 `VmHWM` 读峰值内存、用 `RLIMIT_AS` 设上限 |
| `measure_unix.go` | 其他 Unix（macOS/BSD）用 `getrusage` |
| `measure_windows.go` | Windows 用 Job Object 设内存上限并读峰值提交内存 |
| `memlimit_linux.go` / `memlimit_windows.go` / `memlimit_other.go` | `newMemLimiter` 的平台实现（`assign`/`hit`/`peakMB`/`close`） |
| `proc_other.go` / `proc_windows.go` | 子进程窗口隐藏等平台细节 |
| `checker.go` | **SPJ**：编译 `checker.cpp` 到 `.otk/checker`、`runChecker`、`spjRunOnOutput` |
| `history.go` | `.otk/history.json` 追加/读取/导出、耗时 sparkline |
| `stats.go` | 源码静态统计（行数、括号配对、全角标点检测） |
| `stress.go` | 对拍：编译三件套、逐轮运行、保存反例、计时 |

### 4.4 远端

| 文件 | 职责 |
|---|---|
| `remote.go` | 协议数据结构、多远端配置（`remote.<名>`/`token.<名>`）、`remoteCall`/`remoteDo`、`cmdClone`、`cloneProblem`、`cmdSubmit`、`submitSolution` |
| `remote_test.go` | 协议与命名规则测试 |

### 4.5 模拟赛

| 文件 | 职责 |
|---|---|
| `contest.go` | 数据结构（`contestConfig`/`contestProblem`/`testPoint`/`subtask`）、`importContest`、目录扫描 |
| `contest_cli.go` | `otk contest add/export/dup/ls/judge/rank/rm` 的参数解析与输出 |
| `contest_judge.go` | `judgeContest`（并发编译+评测）、`judgeSubmission`、`scoreContestProblem`（subtask 给分）、结果落盘 |
| `contest_rank.go` | `buildRanking`、并列名次、`rankingCSV`/`rankingMarkdown`、通过率统计、`validateContest` |
| `contest_html.go` | HTML 榜单页导出（含每题明细矩阵） |
| `contest_zip.go` | 比赛数据包导入/导出 |
| `contest_json.go` | `writeJSON`/`readJSON` 小工具 |
| `contest_registry.go` | `~/.otkprofile/contests/` 目录、`nowStamp`、`copyDir`/`copyFile` |
| `contest_dup.go` | 复制一场比赛（不带评测结果） |
| `contest_parallel_test.go` / `contest_spj_test.go` / `contest_filter_test.go` / `contest_gui_test.go` / `contest_zip_test.go` | 比赛相关测试 |

### 4.6 打包

| 文件 | 职责 |
|---|---|
| `project_zip.go` | `otk pack`：项目 → zip（源码 + 样例 + `.otk` 配置，不含产物） |
| `config_zip.go` | 配置 → zip（可选带项目库/令牌） |
| `contest_zip.go` | 比赛 → zip（`contest.json` + `data/` + `source/`） |

### 4.7 GUI

| 文件 | 职责 |
|---|---|
| `gui.go` | `guiApp` 结构、`cmdGui`、窗口/侧栏/工作区外壳、`dirExists` |
| `gui_workspace.go` | 工作区 `DocTabs`：打开/切换/关闭项目页、比赛页 |
| `gui_start.go` | 起始页 |
| `gui_project_list.go` | "全部项目"列表页（表格、排序、批量评测） |
| `gui_groups.go` | 分组树模型、分组增删、侧栏项目树 |
| `gui_overview.go` | 项目"概览"页：时限/内存/编译器/O2/IO/分组、自动保存、导出 zip |
| `gui_source.go` | 源码编辑页（纯文本，带静态检查提示） |
| `gui_judge.go` | 评测页：运行、单点重测、历史、详情弹窗、停止 |
| `gui_stress.go` | 对拍页：轮数、反例浏览、保存为样例 |
| `gui_submit.go` | 提交页：远端状态、轮询、明细 |
| `gui_contest*.go` | 比赛列表、工作台（榜单/题目配置/选手与提交/日志）、编辑器 |
| `gui_dialogs.go` | 新建项目、克隆题目、设置、远端配置、关于、诊断、删除项目 |
| `gui_prefs.go` | GUI 偏好读写、窗口状态记忆、桌面快捷方式 |
| `gui_theme.go` | 主题、字体探测（含 KDE 字体设置）、颜色映射 |
| `gui_os.go` | 打开路径/终端、启动外部编辑器、启动 gdb |
| `gui_terminal_editor.go` | 内嵌终端里跑编辑器的标签页 |
| `gui_widgets.go` / `gui_sheet.go` / `gui_scroll.go` | 自定义控件、浮层面板、滚动辅助 |
| `gui_maximize_windows.go` / `gui_maximize_other.go` | 原生最大化/还原与工作区尺寸 |
| `gui_lang_test.go` / `gui_theme_test.go` / `gui_groups_test.go` 等 | GUI 逻辑测试（不需要真实窗口） |

### 4.8 杂项

| 文件 | 职责 |
|---|---|
| `i18n.go` / `i18n_dict.go` | 翻译函数 `tr()` 与英文字典 |
| `markdown*.go` | 题面 Markdown 渲染 + 数学公式（go-tex） |
| `update.go` / `update_install.go` | 检查更新 / 下载并替换自身 |
| `shortcut*.go` | 桌面快捷方式 / 应用菜单入口 |
| `term_unix.go` / `term_windows.go` | 终端 ANSI、代码页、`otkExit` |

---

## 5. 启动流程逐行拆解

`main()`（`main.go`）的执行顺序是这样的，改入口相关逻辑时按这个顺序理解：

```go
func main() {
    initBaseDir()   // 设置 baseDir = ~/.otkprofile，并确保目录存在
    initColors()    // stdout 是终端才开颜色；Windows 老控制台开不了 VT 就关闭颜色

    args := os.Args[1:]

    if isGuiBinary() {   // 可执行文件名是 otk-gui 等 → 直接进 GUI，忽略参数
        cmdGui()
        return
    }
    if len(args) == 0 {  // 没参数 → 打用法到 stderr，退出码 1
        printUsage(os.Stderr)
        otkExit(1)
    }

    switch resolveCmd(args[0]) {  // 先查 cmdAlias 别名表
    case "init":   cmdInit(args[1:])
    ...
    }
}
```

值得注意的细节：

1. **`initBaseDir` 在一切之前**。如果拿不到 `$HOME`，或者建不了 `~/.otkprofile`，程序直接退出。所有测试如果要碰配置，必须自己把 `baseDir` 指到临时目录（现有测试就是这么做的）。
2. **颜色判定很保守**：`os.Stdout.Stat()` 不是字符设备（比如重定向到文件、被管道接走）就完全不加 ANSI 转义。`red/green/yellow/cyan/reset` 都是空字符串，所以 `fmt.Printf(red+...)` 在非终端下不会输出乱码。
3. **别名表 `cmdAlias`** 是唯一的命令名映射处。加新命令时：先在 `cmdAlias` 里加（含短别名），再在 `switch` 里加 `case`，最后在 `printUsage` 的两段文案里补上（中英各一份）。漏了 `printUsage` 不会崩，但用户看不到。
4. **未知命令**走 `default`，打印红色错误 + `运行 'otk help' 查看帮助。`，退出码 1。
5. `requireNoArgs(args, "status")` 这类调用是"这个命令不接受参数"的保险丝。

`cmdGui()` 的顺序也有讲究（`gui.go`）：

```go
installTranslations()   // 先装 Fyne 的中文词条，再建窗口（控件构造时就会取翻译）
applyFontEnv()          // 字体环境变量必须在 app.NewWithID 之前
applyThemeEnv()         // 主题环境变量同理
a := app.NewWithID(appDesktopID)
a.Settings().SetTheme(newOtkTheme())
...
g := &guiApp{...}
g.build()
```

---

## 6. 磁盘布局：数据到底存在哪

### 6.1 全局目录 `~/.otkprofile/`

```
~/.otkprofile/
├── config                 # 全局配置（ini 格式，键值对）
├── registry               # 项目库：每行一个项目绝对路径
├── templates/             # 自定义模板
│   └── <模板ID>/
│       └── template.json
└── contests/              # 模拟赛
    └── <比赛ID>/
        ├── contest.json   # 比赛配置（时限、子题、选手、提交清单）
        ├── result.json    # 上次评测结果（不随数据包导出）
        ├── data/<题目>/<测试点>.in|.ans|.out
        ├── source/<选手>/<题目>.cpp
        └── .build/        # 评测时的临时编译产物，评测结束删除
```

- `registry` 不是 JSON，就是纯文本：一行一个绝对路径。删掉某行就等于"从项目库移除"，磁盘上的项目目录还在。
- 分组名列表也存在 `config` 里（键 `gui_project_groups`，值用 `|` 连接），而**某个项目属于哪个组**写在项目自己的 `config` 里（键 `group`）。所以项目目录搬走，分组信息跟着走。
- `contests/<id>` 的 `<id>` 是比赛名经 `sanitizeFileName` 处理后的结果（`/ \ : * ? " < > |` 全换成 `_`）。

### 6.2 项目目录

```
任意位置/某题/
├── 某题.cpp               # 源码，文件名固定 = 目录名（codeName）
├── 某题                     # 编译产物（Windows: 某题.exe）
├── 1.in  1.out            # 样例（也认 1.ans）
├── 2.in  2.ans
├── problem.md             # 题面（clone 下来的题会有）
├── checker.cpp            # 存在即启用 SPJ（可用 spj=off 关掉）
├── gen.cpp  brute.cpp     # 对拍用的生成器与暴力
├── .stress/               # 对拍反例：<轮>.in / <轮>.ans / <轮>.out
└── .otk/
    ├── config             # 项目配置（ini）
    ├── samples            # 样例索引：每行一个样例 ID
    ├── history.json       # 评测历史（最多 100 条）
    └── checker(.exe)      # 编译好的 checker
```

历史遗留：老版本用 `<目录名>.ini` 放在项目根。`isProjectRoot` 同时认 `.otk/config` 和 `<目录名>.ini`，`initProjectAtWith` 会把老的 `.ini` 迁移成 `.otk/config` 并删掉旧文件。

### 6.3 一个容易混淆的点：`Name` vs `codeName`

- `project.Name`：**显示名**，来自配置里的 `name`，可以是中文标题（clone 题目时会写成题目标题）。缺省回退到目录名。
- `project.codeName()`：**目录名**，永远等于 `filepath.Base(p.Dir)`。源码文件名、可执行文件名都跟着它走。

所以"把项目改名叫《A+B Problem》"只改 `name`，`.cpp` 文件名不变。旧版本曾用项目名做文件名，`initProjectAtWith` 里有一段"旧标签与目录名不同就重命名 `.cpp`"的兼容逻辑。

---

## 7. 配置系统（ini）

### 7.1 格式

极简 ini，没有 section，只有 `key=value`：

```ini
# Updated by otk (Go version)
group=模拟赛
memory_limit=256
name=A+B Problem
time_limit=1.00
```

解析规则（`parseIni`）：按行切分、`TrimSpace`、空行与 `#`/`;` 开头的行跳过、只按第一个 `=` 切分。写回时 `iniText` 会**按 key 排序**，保证 diff 稳定。

注意：**没有转义、没有引号语义**。值里可以有空格，但不能有换行；`=` 之后的内容整体作为值（包括再出现的 `=`）。

### 7.2 项目配置项（写在 `<项目>/.otk/config`）

| 键 | 含义 | 默认 | 取值范围 / 备注 |
|---|---|---|---|
| `name` | 显示名 | 目录名 | 任意文本；空/缺失回退目录名 |
| `group` | 分组 | 空（未分组） | 不能含 `\|` |
| `tag` | 搜索用的标签 | 空 | `otk se` 会匹配它 |
| `time_limit` | 时限（秒，浮点） | `1.00` | `otk config time 2.5` |
| `memory_limit` | 内存（MB，浮点） | `125` | 判 MLE 用；0/负数视为不限 |
| `version` | 语言标准 | `c++17` | 直接拼成 `-std=<值>` |
| `compiler` | 编译器 | `g++` | `g++` 或 `gcc`；`gcc` + `c++*` 会自动回退 `c17` |
| `o2` | 是否 `-O2` | `1` | `1`/`0` |
| `cflags` | 额外编译参数 | 空 | 按空白切分，支持引号（`splitQuoted`） |
| `threads` | 评测并发数 | `0`（自动） | `0` = `min(NumCPU, 8)`；`1` = 串行 |
| `io_mode` | IO 模式 | 空（标准 IO） | 只有 `file` 表示文件读写 |
| `io_in` | 输入文件名 | `<codeName>.in` | 仅 `io_mode=file` 时有意义 |
| `io_out` | 输出文件名 | `<codeName>.out` | 同上 |
| `spj` | 特殊判题开关 | 空（自动） | `off` 显式关闭；`on` 也接受 |
| `remote_base` | 远端地址 | 空 | 提交/clone 时写入 |
| `remote_id` | 远端题号 | 空 | 提交用 |
| `remote_site` | 站点显示名 | 空 | clone 时写入，仅展示 |

写入入口是 `setProjectConfig`（`config.go`），它同时负责校验和给用户看的结果文案。**加新配置项要改这里**，否则 `otk config <新键>` 会报"未知配置项"。

### 7.3 全局配置项（写在 `~/.otkprofile/config`）

| 键 | 含义 | 备注 |
|---|---|---|
| `editor` | 编辑器命令 | `%s` 会被替换成源码路径；默认 `vim %s`（Windows `notepad %s`） |
| `gui_lang` | 界面语言 | `auto` / `zh` / `en` |
| `remote` | 旧版"默认远端"地址 | 兼容保留 |
| `remote_token` | 旧版默认远端令牌 | 明文 |
| `remote.<名>` | 命名远端地址 | 可多条 |
| `token.<名>` | 命名远端令牌 | 明文 |
| `gui_project_groups` | 已登记分组名 | 用 `\|` 连接 |
| `gui_judge_parallel` | 比赛评测并发 | `0` = 自动；`1..32` 固定 |
| `gui_theme` | 主题 | `auto` / `light` / `dark` |
| `gui_editor_terminal` | 在应用内终端里开编辑器 | 布尔 |
| `gui_project_parent` | 上次新建/克隆项目的父目录 | 路径 |
| `gui_shortcut_asked` | 是否问过"创建快捷方式" | 布尔 |
| `gui_menu_shortcut` | 应用菜单入口是否保留 | `1`/`0` |
| `gui_win_max` / `gui_win_w` / `gui_win_h` / `gui_win_x` / `gui_win_y` | 窗口状态记忆 | GUI 关闭时写 |

### 7.4 环境变量

| 变量 | 影响 | 优先级 |
|---|---|---|
| `OTK_TOKEN` | 远端 Bearer 令牌 | **最高**，覆盖任何配置里的令牌 |
| `SHELL` / `COMSPEC` | `otk cd` 启动哪个 shell | — |
| 主题/字体相关环境变量 | 见 `gui_theme.go` 的 `applyThemeEnv`/`applyFontEnv` | — |

### 7.5 令牌解析顺序（`tokenForBase`）

1. `OTK_TOKEN` 环境变量；
2. 地址完全匹配（去掉末尾 `/`）的命名远端 `token.<名>`；
3. 旧版 `remote_token`。

**注意**：令牌是明文写在 ini 里的。`otk config export` 默认不导出令牌，必须显式加 `-t`。这是有意的设计，见 `config_zip.go` 顶部的注释。

---

## 8. 项目模型

```go
type project struct {
    Name string // 显示名
    Dir  string // 绝对路径
}
```

### 8.1 发现机制

`findProject()` 模仿 git：从 `os.Getwd()` 开始逐级向上，第一个满足 `isProjectRoot(dir)` 的目录就是项目根。所以你在项目的子目录里敲 `otk j` 也能工作。

`isProjectRoot` 认两种布局：

- 新布局：`<dir>/.otk/config` 存在；
- 旧布局：`<dir>/<目录名>.ini` 存在。

### 8.2 初始化

`cmdInit` 解析 `-t/--template` 与可选名称，然后调：

```go
initProjectAtWith(dir, name, tmpl) (project, refreshResult, created, error)
```

它做的事（顺序很重要）：

1. 校验名称（不能是 `.`、`..`，不能含 `/` `\`）；
2. 如果 `.otk/config` 不存在：
   - 若存在旧 `<name>.ini`，把它迁移过来（此时**不用模板的 Props**，老项目以自己配置为准）；
   - 否则套用模板的 `Props`（并做 `{{name}}` 替换）；
   - 补默认值 `time_limit=1.00`、`memory_limit=125`、`version=c++17`、`o2=1`；
   - 写 `.otk/config`；
3. 源码文件 `<codeName>.cpp` 不存在时创建（模板给的骨架，或默认骨架）；旧标签与目录名不同时先尝试改名迁移；
4. 模板的附加文件（`gen.cpp`/`brute.cpp`）和初始样例**只在目标文件不存在时**写入（永不覆盖用户内容）；
5. `registryAdd(dir)` 登记进项目库；
6. `syncSamples(p, true)` 扫描并入库样例。

"已存在就不覆盖"这条在模板里被反复强调：对已有项目再用 `-t` 初始化，不会动任何已有文件。

### 8.3 项目库操作

- `registryAdd` / `registryRemove`：幂等；
- `registryFind(name)` 按**目录名**匹配，可能多个；
- `registryFindUnique` 要求唯一，否则列出所有候选；
- `cmdRm` 两种模式：
  - `--soft`（默认）：`removeOTKData` 删除 `.otk/` 和 `.stress/`，保留源码与样例；
  - `--hard`：`os.RemoveAll(项目目录)`。

---

## 9. 样例系统

### 9.1 文件约定

- 输入：`<id>.in`
- 期望输出：`<id>.ans` **优先**，其次 `<id>.out`

`expectedExt(dir, id)` 决定用哪个后缀；两者都没有时按 `.out` 报缺失。

### 9.2 索引

`.otk/samples` 是纯文本，一行一个样例 ID，保持入库顺序：

```
1
2
sample3
```

`readIndex` / `writeIndex` 负责读写；索引为空时文件被删除。

### 9.3 同步

`syncSamples(p, write)` 扫描项目根目录（**不递归**）：

1. 收集所有 `.in` 的 ID 与所有 `.out`/`.ans` 的 ID；
2. 交集就是"成对"的样例；
3. 新增的追加到索引末尾，失效的（文件被删）从索引移除；
4. 记录 `missingOut`（有 in 没 out）和 `missingIn`（有 out 没 in），由 `printPairWarnings` 提示 `! 1.in 缺少 .out 或 .ans`。

`otk refresh` 就是把结果打印出来（`+ #id` / `- #id`）。`otk init` 和 `clone` 结束时也会自动同步。

### 9.4 读写 API

| 函数 | 用途 |
|---|---|
| `readSample(p, id)` | 返回 (input, output, error) |
| `writeSample(p, id, in, out)` | 写入并登记；沿用已有的 `.ans` 后缀 |
| `deleteSample(p, id)` | 删 `.in`/`.out`/`.ans` 并移出索引 |
| `sampleFilePath(p, id, "in"/"out")` | 拼路径 |

GUI 的"另存为样例"、对拍反例保存都走这几个函数。

---

## 10. 编译系统

### 10.1 参数组装

`compileArgs(src, exe, props)`：

```go
args := []string{"-std=" + version}
if o2 == "1" { args = append(args, "-O2") }
if cflags != "" { args = append(args, splitQuoted(cflags)...) }
args = append(args, src, "-o", exe, "-g")
if compiler == "gcc" { args = append(args, "-lm") }
```

要点：

- **`-g` 永远加**。这样 `otk debug`（gdb）一定有调试信息，用户不用为了调试再改配置。
- `gcc` 只切换二进制并链接 `-lm`，不会注入别的开关；如果 `version` 是 `c++*`，自动改成 `c17`，避免 `gcc -std=c++17` 直接报错。
- `cflags` 用 `splitQuoted` 切分，支持 `-DFOO="a b"` 这种带引号的写法。

### 10.2 三个编译入口

| 函数 | 是否可停止 | 输出 | 使用者 |
|---|---|---|---|
| `compileProject(src, exe, props) bool` | 否 | 只接 stderr，失败时打印并返回 false | `cmdRun` |
| `compileProjectTo(src, exe, props) (log, ok)` | 否 | `CombinedOutput`（stdout+stderr） | `cmdJudge`、checker 编译 |
| `compileProjectStopped(src, exe, props, stopped) (log, ok, aborted)` | **是** | `syncBuffer`，50ms 轮询停止信号，命中就 `Kill` | GUI、对拍、比赛评测 |

为什么 `compileProjectTo` 用 `CombinedOutput`：不同平台/编译器把诊断写 stdout 还是 stderr 并不统一，只接一路偶尔会拿不到错误原因。

### 10.3 警告提取

`parseWarnings(log)` 只挑包含 `": warning:"` 的行。它们不影响判定，只在评测后统计条数（`-v` 时逐条打印）。

### 10.4 CE 处理

`cmdJudge` 里编译失败会打印 `[CE] 编译失败` + 完整日志并 `otkExit(1)`，**不写历史**。

---

## 11. 评测引擎（核心）

这是整个项目最值得先读懂的部分。

### 11.1 数据结构

```go
// 单点结果
type pointResult struct {
    ID       string
    Verdict  string
    WallMS   int64
    MemMB    float64
    MemOK    bool
    Detail   string
    Expected string
    Actual   string
}

// 一次评测
type judgeReport struct {
    CompileLog string
    Warnings   []string
    TimeLimit  float64
    MemLimit   float64
    Points     []pointResult
}

// 一次评测任务
type judgeJob struct {
    ExePath   string
    Dir       string
    Index     []string
    Threads   int
    TimeLimit float64
    MemLimit  float64
    FileIO    *fileIO
    Checker   string        // 非空 = 已编译 checker 的路径
    Stopped   func() bool
}
```

判定常量：`AC`、`WA`、`TLE`、`MLE`、`RE`、`MISSING`（样例文件缺失）。

### 11.2 主流程

```
cmdJudge
 ├─ requireProject / 检查源码存在
 ├─ 读配置（time_limit / memory_limit / threads / io / spj…）
 ├─ compileProjectTo            → 失败直接 CE 退出
 ├─ prepareChecker              → SPJ 编译（需要时）
 ├─ readIndex(p) + filterIndex  → 只测指定样例时过滤
 ├─ judgeThreads(props)         → 并发度
 └─ evalSamples(job, emit, nil)
      ├─ 逐点检查 .in/.ans 存在，缺的标 MISSING
      ├─ 起 N 个 worker 从 channel 取任务
      ├─ runJudgePoint（每个点）
      └─ 过滤掉被中断的空结果，返回按索引顺序的 report
```

`evalSamples` 的并发模型：

- `todo` 是所有可跑的测试点；
- `workers = min(job.Threads, len(todo))`，至少 1；
- 一个无缓冲 channel 派发任务，N 个 goroutine 消费；
- 每个结果写入 `rep.Points[task.index]`（有互斥锁），保证输出顺序稳定；
- `emit` 回调可能被多个 goroutine 同时调用，**调用方自己加锁**（`cmdJudge` 里就包了 `sync.Mutex` 保证整行输出不被截断）；
- `halt()` 在派发前和 worker 内都会检查停止信号，停止后剩余任务不再派发。

### 11.3 单点判定优先级（`runJudgePoint`）

这个 `switch` 的顺序就是判定优先级，改判定时必须理解：

```go
res := runMeasuredStopped(...)
if res.aborted { return pt, true }        // 被用户停止，结果丢弃

switch {
case res.timedOut:
    // TLE
case res.runErr != nil && res.memLimitHit:
    // MLE（Windows 硬限制下分配失败通常表现为崩溃）
case res.runErr != nil && memAllocFailed(res.stderr, job.MemLimit):
    // MLE（按申请大小失败：bad_alloc / cannot allocate memory / out of memory）
case res.runErr != nil:
    // RE，Detail = stderr
case res.memLimitHit || (res.memOK && res.memMB > job.MemLimit):
    // MLE
default:
    expected := normalizeOutput(readFile(out))
    actual   := normalizeOutput(res.stdout)
    if expected == actual && job.Checker == "" {
        // AC
    } else if job.Checker != "" {
        judgeWithChecker(...)   // AC 或 WA，Detail 是 checker 反馈
    } else {
        // WA，记录 Expected/Actual 供 -v 展示
    }
}
```

为什么要有 `memAllocFailed`：内存硬限制是按**单次申请大小**生效的，`vector` 扩容或一次 `new` 一大块，可能驻留内存才 60~70MB（限额 125MB）就失败了，峰值采样根本到不了上限。这时 stderr 里通常有 libstdc++ 的 `terminate called after throwing an instance of 'std::bad_alloc'`，据此判 MLE 比判 RE 更符合 OI 语义。

### 11.4 输出比较

```go
func normalizeOutput(s string) string {
    return strings.TrimSpace(strings.ReplaceAll(s, "\r\n", "\n"))
}
```

只做两件事：`CRLF → LF`、去首尾空白。**不做**逐行 trim、不忽略行末空格、不忽略多余空行。这是刻意的（和多数 OJ 的默认行为一致）；如果要做"宽松比较"，正确位置是 `normalizeOutput` 或 SPJ，不要散落在各处。

### 11.5 测量与限制（`measure.go` + 平台文件）

`runMeasuredStopped(exe, inPath, workDir, timeLimitSec, memLimitMB, stopped, fio)` 做这些事：

1. **运行目录**：默认就是项目目录；文件读写模式下建一个 `.otk-io-*` 临时目录，把输入复制成 `fio.In`，程序在临时目录里跑，结束后读 `fio.Out` 作为输出。这样并发评测多个点不会互相踩踏，也不会在项目里留中间文件。
2. **启动进程**：`cmd.Dir = runDir`，标准 IO 模式下把 `inPath` 接到 stdin。
3. **内存硬限制**：`newMemLimiter(memLimitMB)` → `assign(cmd)`。Linux 用 `RLIMIT_AS`，Windows 用 Job Object，其他平台忽略。
4. **峰值内存探针**：`startMemProbe(cmd)`，进程结束后读。Linux 走 `/proc` 的 `VmHWM`；macOS/BSD 用 `getrusage` 的 `ru_maxrss`（只有 macOS 单位是字节，其他是 KB，见 `maxrssToMB`）；Windows 读 Job Object 的峰值提交内存。
5. **计时**：`time.Since(start)` 的墙钟时间（毫秒）。不是 CPU 时间。
6. **超时/停止**：`time.Timer` 与取消 channel 二选一，谁先到就 `Kill`；`timedOut` 与 `aborted` 分别标记。
7. **输出**：stdout/stderr 都收进带锁的 `syncBuffer`；文件读写模式下 stdout 被 `fio.Out` 的文件内容覆盖，没写出文件会在 stderr 追加 `[otk] 程序未写出 xxx.out`（判 WA 而不是报错，对使用者更有用）。

返回值 `runResult` 字段：`wallMS`、`memMB`、`memOK`、`timedOut`、`aborted`、`memLimitHit`、`runErr`、`stdout`、`stderr`。

**测量不可用**时 `memOK=false`，CLI 显示 `N/A`，判定里也不会误判 MLE。

### 11.6 并发度

```go
func judgeThreads(props) int {
    n := atoiDefault(props["threads"], 0)
    if n <= 0 { n = min(runtime.NumCPU(), 8) }
    if n < 1  { n = 1 }
    return n
}
```

### 11.7 输出格式

`printJudgePoint` 的输出形如：

```
编译 aplusb.cpp ... ok
评测 aplusb (1.00s / 125MB · 8 线程 · 特殊判题)
  #1  AC    2ms 4.36MB
  #2  WA    3ms 4.40MB
```

- `TLE` 会显示 `>1000ms`（即时限）；
- `RE`/`MLE`/`WA` 显示实际耗时与内存；
- `-v` 时：RE 打 stderr 前 6 行，WA 打"期望/实际" diff（SPJ 的 WA 打 checker 反馈），编译警告逐条列出。

退出码：全部 AC → 0；否则 1。

### 11.8 只测指定样例

`otk j 2 3` 或 `otk j #2`：`filterIndex` 会校验编号存在，然后只跑这些点。**单点重测不写历史**（`if len(only) == 0 { appendHistory(...) }`），避免刷屏。

---

## 12. 特殊判题 SPJ

### 12.1 启用条件

`spjEnabled(p, props)`：`checker.cpp` 存在，且配置 `spj` 不是 `off`。

### 12.2 编译

`prepareChecker` 把 `checker.cpp` 编到 `.otk/checker(.exe)`：

- 产物比源码新 → 直接复用；
- 否则用 `compileProjectTo` 重编（只传 `version`，不带 `-O2` 等）；
- 失败时 `cmdJudge` 打 `[CE] checker 编译失败` 并退出。

### 12.3 运行协议

与 testlib 一致的**位置参数**：

```
checker <输入文件> <选手输出文件> <期望输出文件>
```

- 退出码 `0` → AC；
- 非 0 → WA；
- stdout/stderr 的内容会作为反馈（`Detail`）展示给用户；
- **15 秒超时**：正常 checker 毫秒级返回，超时说明写挂了，超时也判 WA 并提示检查 `checker.cpp`。

### 12.4 选手输出怎么交给 checker

选手输出在内存里，`spjRunOnOutput` 会在期望输出同目录下建 `.otk-chk-*.out` 临时文件，调用 checker，结束后删除。文件读写模式与标准 IO 模式共用这条路径。

### 12.5 判定顺序

只有在"正常跑完且没超时/超内存/RE"之后才会问 checker。TLE/MLE/RE 不会被 SPJ 覆盖。

---

## 13. 评测历史

- 位置：`<项目>/.otk/history.json`
- 上限：`historyMax = 100`，超出丢最旧
- 写入时机：完整评测（`cmdJudge` 且没指定样例）
- 单条内容：

```json
{
  "time": "2026-12-01 10:00:00",
  "passed": 3,
  "total": 5,
  "time_limit": 1,
  "mem_limit": 125,
  "points": [ { "ID": "1", "Verdict": "AC", "WallMS": 2, "MemMB": 4.4 } ]
}
```

注意 `points` 直接序列化 `pointResult`，所以 JSON 里字段名是 Go 的字段名（首字母大写），**没有** `json` tag。改字段名会破坏旧历史文件的解析（旧文件解析失败时 `readHistory` 返回 nil，表现为"历史为空"，不会崩）。

CLI 展示：

```
最慢点耗时趋势（旧 → 新）  ▁▂▃▅█

2026-12-01 10:00:00  3/5  WA  (1.00s / 125MB)
```

`sparkline` 把最慢点耗时映射到 `▁▂▃▄▅▆▇█`。

导出：`otk history -e json|csv [次数]`，写到当前目录 `history-<codeName>.json/csv`。CSV 表头是中文，UTF-8 无 BOM（Excel 打开中文可能乱码；比赛榜单的 CSV 是带 BOM 的，两者不同）。

`clearHistory(p)` 删除整个历史文件（GUI 里"清空历史"用）。

---

## 14. 对拍（stress）

### 14.1 前提

项目根下同时存在：

- 正解：`<codeName>.cpp`
- 生成器：`gen.cpp`
- 暴力：`brute.cpp`

### 14.2 编译

`runStress` 依次编译三者：

| 目标 | 使用配置 |
|---|---|
| `gen.cpp` | 固定 `{version: c++17, o2: 0}` |
| `brute.cpp` | 同上 |
| 正解 | 项目配置（含 `O2`、`cflags` 等） |

产物是项目目录下的 `gen`、`brute`、`<codeName>`，**结束时会删掉**（`cleanupStressFiles`），不污染项目。

### 14.3 每一轮

```
gen       → 造输入（stdin 为空）
brute     ← 输入 → 标准答案
正解      ← 输入 → 选手答案
normalizeOutput 后比较
```

- `gen`/`brute` 时限 30 秒；
- 正解时限 = `time_limit × 3`，且不少于 15 秒（压测数据通常比官方数据大，给余量）；
- 任一程序超时 → 终止并报 `第 N 轮: xxx 超时 (TLE)`；
- 任一程序非零退出 → 报 `第 N 轮: xxx 运行时错误 (RE)`；
- 不一致 → 保存反例到 `.stress/<轮>.in`、`<轮>.ans`（标准答案）、`<轮>.out`（正解输出）。

第一次 WA 就停止（`keepGoing=false` 时）。GUI 里可以开"继续收集多个反例"，对应 `runStress(..., keepGoing=true, ...)`。

### 14.4 进度与中断

- 阶段事件 `compile` / `start` / `round`，CLI 用 `\r` 覆盖同一行显示 `  37/100`；
- Ctrl+C 触发 `stopped()`，当前轮结束后中断，返回 `Stopped=true`，退出码 130；
- 耗时统计：gen / brute / 项目的累计耗时 + 最慢一轮。

### 14.5 文件读写题

只有**正解**走文件读写（`projFIO`），`gen`/`brute` 仍然用标准输入输出——因为它们是你自己写的工具，不该被题目的 IO 约定绑住。

---

## 15. 源码静态检查

`stats.go` 的 `codeStatsOf(src)` 在 GUI 源码页显示，不参与编译。

统计内容：

- 行数 / 非空行 / 注释行（`//`、`/* */`、`*` 开头）
- 字符数（rune）与字节数
- `{}`、`()`、`[]` 的未闭合数量
- **全角标点检测**：`；：，。（）「」『』“”‘’【】《》？！` 等出现在代码（非注释、非字符串、非字符常量）中时，报告行号

这几项针对的是新手最常见的编译错误来源（中文输入法打出的全角分号、括号不配对）。

`statsSummary(cs)` 生成摘要文本，GUI 里直接展示。

---

## 16. 远端 OJ 协议（API）

规范全文在仓库根目录的 `PROTOCOL.md`（v1）。这里讲"实现视角"的要点，方便你改客户端或写服务端。

### 16.1 通用约定

| 项 | 值 |
|---|---|
| 传输 | HTTP/HTTPS |
| 内容类型 | `application/json; charset=utf-8` |
| 路径前缀 | `/otk/v1` |
| 认证 | 可选，`Authorization: Bearer <token>` |
| 错误 | 非 2xx，响应体建议 `{"error": "人类可读原因"}` |
| 客户端超时 | 15 秒（`remoteHTTP`） |
| 响应体读取上限 | 1 MiB（`io.LimitReader`） |

路径前缀刻意放在 `/otk/` 下，避免和 OJ 自己的 `/api/...` 撞车；不兼容变更升 `/otk/v2`。

### 16.2 端点 1：获取题目

```
GET {base}/otk/v1/problems/{id}
```

响应：

```json
{
  "id": "P1007",
  "title": "有偿参观",
  "site_name": "NLOJ",
  "statement": "# 有偿参观\n\n给定两个整数，输出它们的和。\n",
  "time_limit_ms": 1000,
  "memory_limit_mb": 128,
  "samples": [
    { "input": "3 5\n", "output": "8\n" },
    { "input": "10 -2\n", "output": "8\n" }
  ]
}
```

对应 Go 结构（`remote.go`）：

```go
type remoteProblem struct {
    ID            string         `json:"id"`
    Title         string         `json:"title"`
    SiteName      string         `json:"site_name"`
    Statement     string         `json:"statement"`
    TimeLimitMS   int            `json:"time_limit_ms"`
    MemoryLimitMB float64        `json:"memory_limit_mb"`
    Samples       []remoteSample `json:"samples"`
}
```

`site_name`、`statement` 是向后兼容的可选扩展；缺失时旧客户端忽略、新客户端回退原行为。

**客户端落地行为**（`cloneProblem`）：

1. 题目目录名 = `{域名首段}-{题号}`，例如 `https://xxxoj.ac/problem/123` → `xxxoj-123`；不安全字符统一替换成 `-`（`cloneNameRe`）；
2. 目录已存在 → 拒绝；
3. **先发网络请求，成功后才建目录**（失败不留残骸）；
4. 初始化项目；
5. `title` 写入配置 `name`（空白压缩成单个空格）；`time_limit_ms/1000` 写入 `time_limit`；`memory_limit_mb` 写入 `memory_limit`；`site_name` 写入 `remote_site`；`remote_base`/`remote_id` 供提交用；
6. 题面写 `problem.md`（无题面但有标题时写 `# <title>`）；
7. 样例写 `1.in/1.out`、`2.in/2.out`…，然后 `syncSamples`。

### 16.3 端点 2：提交

```
POST {base}/otk/v1/submissions
Content-Type: application/json
```

请求：

```json
{ "problem": "P1007", "language": "cpp", "source": "#include <cstdio>\n..." }
```

成功响应（200/201）：

```json
{ "id": "42" }
```

`id` 字符串或数字都行，客户端统一按字符串处理。

### 16.4 端点 3：查询提交

```
GET {base}/otk/v1/submissions/{id}
```

响应：

```json
{
  "id": "42",
  "verdict": "WA",
  "score": 60,
  "max_score": 100,
  "time_ms": 112,
  "memory_kb": 1024,
  "detail": "",
  "test_points": [
    { "index": 1, "verdict": "AC", "score": 30, "time_ms": 12, "memory_kb": 980, "detail": "" },
    { "index": 2, "verdict": "AC", "score": 30, "time_ms": 11, "memory_kb": 960, "detail": "" },
    { "index": 3, "verdict": "WA", "score": 0, "time_ms": 8, "memory_kb": 900,
      "detail": "第 3 组数据:\n  期望 8\n  实际 7" }
  ]
}
```

对应结构：

```go
type remoteVerdict struct {
    ID       string            `json:"id"`
    Verdict  string            `json:"verdict"`
    Score    int               `json:"score"`
    MaxScore int               `json:"max_score"`
    TimeMS   int64             `json:"time_ms"`
    MemoryKB int64             `json:"memory_kb"`
    Detail   string            `json:"detail"`
    Points   []remoteTestPoint `json:"test_points"`
}
```

### 16.5 verdict 取值

| verdict | 含义 | 是否终态 |
|---|---|---|
| `Pending` / `Judging` | 未出结果 | 否，继续轮询 |
| `AC` | 通过 | 是 |
| `WA` | 答案错误 | 是 |
| `TLE` | 超时 | 是 |
| `MLE` | 超内存 | 是 |
| `RE` | 运行错误 | 是 |
| `CE` | 编译错误（`detail` 放编译器输出） | 是 |
| `SE` | 服务端内部错误 | 是 |

客户端按**大写**比较（`strings.ToUpper(strings.TrimSpace(...))`），服务端大小写不敏感。

### 16.6 提交与轮询实现

`submitSolution(p, wait, onVerdict, stopped)`：

1. 读项目配置的 `remote_base` / `remote_id`，缺任一则报错；
2. 读 `<codeName>.cpp`，构造 `remoteSubmission{Language: "cpp"}`；
3. `POST` 拿提交号；空则报"远端未返回提交号"；
4. `wait=false` 直接返回（`otk submit -q`）；
5. 轮询：**每 2 秒**一次，**120 秒**超时；
6. 非 `PENDING/JUDGING/空` 即视为终态，返回结果；
7. `stopped()` 返回 true 时提前结束（GUI 的"停止等待"按钮）。

CLI 输出：

```
已提交 42（P1007 @ https://xxxoj.ac）
WA  60/100  112ms 1024KB
  #1  AC   12ms 980KB  30分
  #2  AC   11ms 960KB  30分
  #3  WA   8ms 900KB  0分
    第 3 组数据:
      期望 8
      实际 7
```

非 AC 时退出码 1。

### 16.7 多远端配置

- 旧版：`remote` + `remote_token`（显示名"默认"）
- 命名远端：`remote.<名>` + `token.<名>`
- `listRemotes()` 把两者合并成一个列表（默认在前，命名按名字排序）
- `saveRemote(name, base, token)`：`token` 为空表示保持原令牌
- `removeRemote(name)`：删除地址与令牌
- `defaultRemoteBase()`：旧版 `remote` 优先，否则第一条命名远端
- `otk clone` 支持 `-r <远端名>` 按名字选远端

`remoteCall` 与 `remoteDo` 是同一套逻辑的两个版本：前者失败直接 `fatal`（CLI），后者返回 `error`（GUI / 需要自行处理的场景）。**新增远端调用时优先用 `remoteDo`**，在 CLI 层再决定要不要 `fatal`。

---

## 17. 模拟赛系统

### 17.1 上传目录结构

```
某次模拟赛/
├── data/
│   ├── aplusb/
│   │   ├── 1.in  1.ans
│   │   └── 2.in  2.ans
│   └── maxsub/
│       └── ...
└── source/
    ├── 张三/
    │   ├── aplusb.cpp
    │   └── maxsub.cpp
    └── 李四/
        └── aplusb.cpp
```

导入要求 `data/` 与 `source/` **都存在**，否则直接报错（尽早发现路径填错）。

扫描规则：

- `data/<题目>/` 下同时有 `.in` 和 `.ans`/`.out` 才算一个测试点；没有 `.in` 的目录不算题目；
- `source/<选手>/<题目>.cpp`，题目名不在 `data/` 里的源码忽略（比如随手放的模板）；
- 测试点默认 `{Subtask: -1, Score: 10}`；题目默认 `TimeMS: 1000, MemMB: 256`。

### 17.2 `contest.json` 完整字段

```json
{
  "name": "2026 冬季模拟赛",
  "imported_at": "2026-12-01 10:00:00",
  "source_dir": "/home/user/Downloads/某次模拟赛",
  "problems": [
    {
      "name": "aplusb",
      "title": "A+B Problem",
      "time_ms": 1000,
      "mem_mb": 256,
      "io_file": false,
      "io_in": "",
      "io_out": "",
      "spj": false,
      "compiler": "g++",
      "statement": "## 题意\n...",
      "tests": [
        { "id": "1", "subtask": 0, "score": 10, "time_ms": 0, "mem_mb": 0 },
        { "id": "2", "subtask": 1, "score": 20 }
      ],
      "subtasks": [
        { "name": "Subtask 1", "score": 30, "mode": "all", "tests": ["1"] },
        { "name": "Subtask 2", "score": 70, "mode": "sum", "tests": ["2", "3"] }
      ]
    }
  ],
  "players": [ { "name": "张三" }, { "name": "李四" } ],
  "sources": [
    { "player": "张三", "problem": "aplusb", "path": "source/张三/aplusb.cpp" }
  ]
}
```

| 字段 | 类型 | 说明 |
|---|---|---|
| `name` | string | 比赛名 |
| `imported_at` | string | 导入时间 |
| `source_dir` | string | 原始上传目录（仅记录） |
| `problems[].name` | string | 题目名，必须与 `data/<名>` 一致 |
| `problems[].title` | string | 显示标题，可空 |
| `problems[].time_ms` | int64 | 时限（毫秒） |
| `problems[].mem_mb` | float64 | 内存（MB） |
| `problems[].io_file` | bool | 是否文件读写 |
| `problems[].io_in` / `io_out` | string | 文件名，空则 `<题目名>.in/out` |
| `problems[].spj` | bool | 是否特殊判题（且 `checker.cpp` 存在） |
| `problems[].compiler` | string | `g++`（缺省）或 `gcc` |
| `problems[].statement` | string | 题面 Markdown |
| `problems[].tests[]` | array | 测试点：`id`（不含后缀）、`subtask`（-1 表示独立）、`score`、可选 `time_ms`/`mem_mb` 覆盖 |
| `problems[].subtasks[]` | array | 子任务：`name`、`score`、`mode`（`all`/`any`/`sum`）、`tests`（测试点 id 列表） |
| `players[]` | array | 选手 |
| `sources[]` | array | 提交：`player`、`problem`、`path`（相对比赛目录，正斜杠） |

**路径统一用 `filepath.ToSlash`**，这样比赛目录整体搬走、跨平台导入都不会失效。

### 17.3 三种 subtask 模式

| 模式 | 判定 | 得分 |
|---|---|---|
| `all` | 子任务下**全部**测试点 AC | 满分 |
| `any` | **任意**一个测试点 AC | 满分 |
| `sum` | 按通过比例 | `score × 通过数 / 总数` |

没有配置任何 subtask 时，退回"每点独立计分"，即把所有 AC 的测试点 `score` 相加。

`scoreContestProblem` 是唯一实现，`scoreContestProblem(prob, verdicts) (total, []subtaskOutcome)`。

### 17.4 评测流程

```
judgeContest(contest, emit, stopped)
 ├─ c.Dir 转绝对路径（Windows 上 exec 的相对 cmd.Dir 会直接失败）
 ├─ 收集题目名列表
 ├─ 无提交 → 报错
 ├─ 建 .build/，defer 删除
 ├─ 编译 checker：每道开了 SPJ 的题编译一次，所有选手共用
 │   失败 → emit 提示，本题退回普通比对
 ├─ 并发度 = contestParallelism()
 │   默认 NumCPU-1，上限 8；或全局配置 gui_judge_parallel（1..32）
 ├─ 每个 (选手, 题目) 一个 goroutine，sem 限制并发
 │   └─ judgeSubmission
 │        ├─ 编译（-std=c++17、-O2，或题目指定 gcc）
 │        ├─ 可执行文件名 <选手>__<题目>，避免并发覆盖
 │        ├─ 逐测试点 runMeasuredStopped
 │        │   ├─ 单点 time_ms / mem_mb 可覆盖题目默认
 │        │   ├─ 判定顺序与本地评测一致（TLE → MLE → RE → 比对）
 │        │   ├─ SPJ 优先于文本比对
 │        │   └─ 文件读写题用题目级 fileIO
 │        └─ scoreContestProblem → 题目得分
 ├─ 结果按 (选手, 题目) 排序
 └─ emit 进度：compile / run / done，Percent = 已完成数 / 总数
```

进度事件 `judgeEvent{Kind, Player, Problem, Message, Percent}`，GUI 只用一行百分比显示，不挤压侧边栏。

结果落盘：`<比赛目录>/result.json`。

### 17.5 `result.json` 结构

```json
{
  "contest_name": "2026 冬季模拟赛",
  "judged_at": "2026-12-01 11:00:00",
  "problems": ["aplusb", "maxsub"],
  "results": [
    {
      "player": "张三",
      "problem": "aplusb",
      "score": 40,
      "compile_ok": true,
      "compile_log": "",
      "subtasks": [
        {
          "name": "Subtask 1",
          "score": 30,
          "awarded": 0,
          "mode": "all",
          "passed": false,
          "tests": [
            { "id": "1", "verdict": "AC", "time_ms": 2, "mem_mb": 4.2 },
            { "id": "2", "verdict": "WA", "time_ms": 3, "mem_mb": 4.3 }
          ]
        }
      ],
      "tests": [ ... ]   // 无 subtask 时逐点结果
    }
  ]
}
```

### 17.6 榜单

`buildRanking(c, res)`：

1. 选手集合 = `Cfg.Players` ∪ 结果里出现过的选手（手改配置不会漏人）；
2. 每行：各题得分、总分、满分题数、缺交题数；
3. 排序：**总分降序**，同分按**选手名升序**；
4. 并列：总分相同的行沿用上一行的名次（标准 OI 并列规则）。

辅助函数：

- `fullScoreOf(c, problem)`：有 subtask 时是 subtask 分数之和，否则是测试点分数之和；
- `totalFullScore(c)`：整场满分；
- `passRates(c, res)`：每题满分人数 / 参赛人数；
- `validateContest(c)`：检查空题目、空子任务、引用了不存在的测试点、总分为 0、没有提交等，返回告警文本。

导出格式：

| 入口 | 格式 | 特点 |
|---|---|---|
| `otk contest rank` | 终端表格 | 直接看 |
| `otk contest rank -w rank.html` | HTML | 完整榜单页 + 每题明细矩阵 |
| `rankingCSV` | CSV | 带 UTF-8 BOM，Excel 友好；用 `encoding/csv` 转义 |
| `rankingMarkdown` | Markdown | 适合贴群聊/issue；竖线与换行会被转义 |

注意：**并列名次在排序后统一算**，所以并列的两行在表格里名次相同，但顺序仍按姓名。

### 17.7 CLI 子命令

```
otk contest add <上传目录|数据包.zip> [名称]
otk contest export <名称> [zip 路径]
otk contest dup <名称> [新名称]
otk contest ls
otk contest judge [名称]
otk contest rank [名称] [-w 文件]
otk contest rm <名称>
```

`otk contest` 后直接跟参数时，参数被当作比赛名并评测（最常用操作）。`add` 会自动识别 `.zip`：有 `contest.json` 就恢复配置，没有就当普通上传目录重新扫描。

导出时**不打包** `result.json` 和 `.build/`：结果与本机编译器/CPU 绑定，搬过去只会误导。

### 17.8 GUI 工作台

比赛页有四个标签页：

| 标签 | 内容 |
|---|---|
| 榜单 | 表格、导出 HTML |
| 题目配置 | 可视化增删题目 / subtask / 测试点分值 / 题面，改完自动写回 `contest.json` |
| 选手与提交 | 补交源码、改名、删除 |
| 评测日志 | 实时进度 + 每份提交详细结果 |

---

## 18. 三种 zip 打包格式

### 18.1 项目包（`otk pack`）

```
<目录名>.cpp
*.in / *.out            # 项目根下的样例
checker.cpp / problem.md 等其它文件
.otk/config
.otk/samples
.otk/history.json
```

**不打包**：可执行文件、`.otk/checker`、`.build/`、`.git`、`.svn`、`.hg`。

结构是扁平的（根下就是项目内容），解压出来可以直接用"新建项目"指向该目录。规模限制与 zip 炸弹防护见 `project_zip.go`。

### 18.2 配置包（`otk config export/import`）

```
otk-config.json      # 清单：app / version / exported_at / host / with_registry / with_tokens
config               # 全局配置
registry             # 可选（-r）
```

规则（`config_zip.go` 顶部注释写得很清楚）：

1. **令牌默认不导出**。`token.*` 是明文凭据，要带必须显式 `-t`；
2. **导入按 key 合并，不整文件覆盖**。默认只补本地没有的项，`-f` 才覆盖同名项——避免把新机器上刚配好的 `editor` 冲掉；
3. 解压总量上限 8 MB、条目上限 2000（防 zip 炸弹）。

### 18.3 比赛包（`otk contest export`）

```
contest.json
data/<题目>/<测试点>.in / .ans(.out)
source/<选手>/<题目>.cpp
```

上限：8 GiB、200000 个文件（同样防炸弹）。不打包 `result.json` 和 `.build/`。

---

## 19. 图形界面（GUI）架构

### 19.1 外壳

```go
type guiApp struct {
    app fyne.App
    win fyne.Window

    dirs    []string   // 项目库全部目录
    visible []string   // 过滤后的

    search *widget.Entry
    tree   *widget.Tree
    ...

    workspace *container.DocTabs               // 顶层标签：项目 / 比赛 / 静态页
    tabs      map[*container.TabItem]*workspaceTab

    mode     string  // start / project / projects / contest
    page     *projectPage
    contest  *contestPage

    sheet     fyne.CanvasObject  // 浮层面板（设置、新建项目…）
    sheetBase fyne.CanvasObject
    ...
}
```

几个值得知道的实现选择：

- **工作区用 `container.DocTabs`**：每个打开的项目/比赛是一个可关闭的标签，`tabs` 映射保存标签与页面对象的对应关系，`findWorkspaceTab(kind, id)` 做去重（同项目不会开两个标签）。
- **浮层面板不用 `canvas.Overlays()`**：overlay 会顶替 canvas 的焦点管理器，导致面板里的输入框收不到按键。所以 `showWideDialog` 自己实现"替换窗口内容 + 关闭时还原"（`sheet`/`sheetBase`/`sheetRestore`）。
- **窗口最大化**：不用 `SetFullScreen`（会吃掉标题栏），也不用 `Resize(屏幕尺寸)`（会盖住任务栏）；Windows 用原生 `ShowWindow(SW_MAXIMIZE)`，其他平台记录状态自行处理。
- **窗口状态记忆**：关闭时把最大化状态与尺寸/位置写进全局配置 `gui_win_*`，下次启动恢复。

### 19.2 项目页

`projectPage` 内部是一个 `DocTabs`，包含：

| 页面 | 文件 | 说明 |
|---|---|---|
| 概览 | `gui_overview.go` | 时限/内存/编译器/语言标准/O2/IO/分组；改动自动保存（`autoSave` + `markDirty`）；导出项目 zip |
| 源码 | `gui_source.go` | 文本编辑、静态检查提示、保存 |
| 评测 | `gui_judge.go` | 运行、停止、单点重测、历史、详情、分数卡 |
| 对拍 | `gui_stress.go` | 轮数、进度、反例浏览/保存为样例/管理 |
| 提交 | `gui_submit.go` | 远端状态、提交、轮询、明细 |
| 编辑器 | `gui_terminal_editor.go` | 在应用内终端里启动外部编辑器（可选显示题面） |

评测页的关键点：`judgePage.run()` 在 goroutine 里跑 `evalSamples`，用 `fyne.Do`/`fyne.DoAndWait` 回主线程更新 UI；`stop()` 设置一个原子标志，引擎的 `Stopped` 回调读它。

### 19.3 侧栏

`projectTreeModel` 把"分组 + 项目"组织成树：

- 组节点 ID：`group:<name>`
- 项目节点 ID：`project:<dir>`
- 特殊组：未分组
- `children(uid)` 返回子节点；`dirForID` / `nameForID` 反向查

搜索框过滤后重建模型；`count` 标签显示数量。

### 19.4 主题与字体

`gui_theme.go`：

- `themeLabels()` 给出可选主题；`gui_theme` 存 `auto/light/dark`；
- `applyThemeEnv` 设置 Fyne 的主题环境变量（必须在 `app.New` 之前）；
- `applyFontEnv` 处理中文字体：优先 KDE 设置（`kdeFontFamily`）、`fc-match` 探测、内置候选路径；
- `newOtkTheme()` 实现 `fyne.Theme`，`Color()` 里做 verdict 配色（AC 绿、其他红）与明暗变体。

### 19.5 偏好

`gui_prefs.go` 的 `guiPref/guiPrefBool/guiPrefInt` 与 `setGuiPref*` 都读写 `~/.otkprofile/config`，键名加 `gui_` 前缀，避免和项目/远端配置混在一起。

---

## 20. 国际化（i18n）

设计非常"低技术"但很实用：

```go
func tr(s string) string {
    if uiLangIsEnglish() {
        if en, ok := enUI[s]; ok { return en }
    }
    return s
}
```

- **中文原文就是 key**，英文词典 `enUI`（在 `i18n_dict.go`，80KB）给出映射；
- 没收录的词条在英文模式下回退中文原文（不会崩，只是没翻译）；
- 语言偏好 `gui_lang`：`auto` / `zh` / `en`，**改完要重启**；
- `installTranslations()` 额外把中文词条注册给 Fyne 自身控件（`zh-Hans` locale），和应用自己的 `tr()` 是两套；
- `i18n_dict_test.go` 会检查词条完整性（比如 `tr` 用到的键是否都有英文），加新文案后跑测试能发现漏翻。

**加文案的正确姿势**：代码里写中文 `tr("...")`，然后往 `enUI` 里补英文键值。不要写 `tr("中文")` 却在字典里用英文当 key。

---

## 21. 更新、安装与发布

### 21.1 检查更新

`update.go`：

1. 先查 `https://v4.gh-proxy.org/https://api.github.com/repos/Gr3yPh/OierToolKit/releases/latest`（国内加速）；
2. 失败回退站点清单 `https://otk.gr3yph4ntom.cn/version.json`（兼容旧客户端）；
3. 再回退直连 GitHub API。

拿到版本后用 `parseSemver` 校验，和当前 `otkVersion` 比较；有新版则提示。

### 21.2 自更新

`update_install.go`：

- 按平台拼资产名：`otk-linux-amd64.tar.gz` / `otk-darwin-arm64.tar.gz` / `otk-windows-amd64.zip`；
- 下载 → 解压到临时目录 → 校验 → 替换当前可执行文件（Windows 需要先重命名旧文件）；
- `updatePackage.cleanup()` 在安装完成后删临时目录。

### 21.3 安装脚本

- `install.sh`（Linux/macOS）、`install.ps1`（Windows）：从站点下载对应发行包，放进 PATH，并生成 `otk-gui` 入口。
- `scripts/build-windows.sh`、`scripts/build-linux.sh`：本地交叉/原生构建辅助。
- `scripts/gen-contest-demo.py`：生成一场演示比赛的数据。
- `scripts/wsl-*.sh`：WSL 环境下的内存限制自检（对应 `memlimit_linux.go` 的行为）。

### 21.4 发布流程（`.github/workflows/release.yml`）

触发：推 `v*` tag，或手动 `workflow_dispatch`（只同步清单）。

构建矩阵：

| OS | Arch | Runner | 备注 |
|---|---|---|---|
| linux | amd64 | ubuntu-latest | |
| linux | arm64 | ubuntu-24.04-arm | |
| windows | amd64 | windows-latest | 编两份 exe |
| darwin | amd64 | macos-latest | 用 `clang -arch x86_64` 交叉编译 |
| darwin | arm64 | macos-latest | |

因为 Fyne 需要 cgo，**不能交叉编译**，每个平台用原生 runner。

步骤要点：

1. Windows 先用 `goversioninfo` 从 `versioninfo.json` 生成 `resource_windows_amd64.syso`（图标 + 文件属性）；
2. `go test ./...`（失败则该平台标红，但不取消其他平台：`fail-fast: false`）；
3. 构建时 `-ldflags="-s -w -X main.otkVersion=$TAG"`，Windows GUI 版额外 `-H windowsgui`；
4. 打包成 `otk-<os>-<arch>.tar.gz` / `.zip`，包内只有 `otk` 与 `otk-gui`；
5. 创建 Release 并上传资产，changelog 由 `git log` 生成；
6. `manifest` job 生成 `version.json`（`{version, page, github}`）并上传到镜像站（需要 repo secrets `MIRROR_UPLOAD_URL` / `MIRROR_UPLOAD_TOKEN`；fork 上失败不算发布失败）。

---

## 22. 平台相关代码

文件名后缀 `_linux` / `_windows` / `_unix` / `_other` 是 Go 的构建约束，自动按平台选择。改逻辑时**不要**把这些文件合并——它们的存在就是为了隔离平台差异。

| 关注点 | Linux | Windows | 其他 Unix |
|---|---|---|---|
| 峰值内存 | `/proc/.../VmHWM`（`measure_linux.go`） | Job Object 峰值提交内存（`measure_windows.go`） | `getrusage` 的 `ru_maxrss`（`measure_unix.go`） |
| 内存硬限制 | `RLIMIT_AS`（`memlimit_linux.go`） | Job Object 内存上限（`memlimit_windows.go`） | 忽略（`memlimit_other.go`） |
| 终端 | `term_unix.go`：`otkExit` 直接 `os.Exit`，`termDiag` 打 `TERM` | `term_windows.go`：VT 开关、代码页 65001、退出时还原 | 同 Unix |
| 子进程窗口 | `proc_other.go`：空实现 | `proc_windows.go`：`hideProcWindow` 防黑框 | 同 Unix |
| 窗口最大化 | `gui_maximize_other.go`：不支持原生，返回 false | `gui_maximize_windows.go`：`user32` 调用 | 同 Unix |
| 快捷方式 | `shortcut_unix.go`：`.desktop` | `shortcut_windows.go`：`.lnk` | `shortcut.go` 公共逻辑 |

关于 `ru_maxrss` 的单位：只有 **macOS 是字节**，Linux/BSD 是 KB。`maxrssToMB(goos, maxrss)` 里写死了这条规则，改动前先确认目标系统的 `getrusage(2)` 手册。

---

## 23. 测试地图

| 测试文件 | 覆盖内容 |
|---|---|
| `config_zip_test.go` | 配置导出/导入、合并规则、令牌开关、防炸弹 |
| `contest_filter_test.go` | 比赛列表筛选/排序 |
| `contest_gui_test.go` | 比赛 GUI 逻辑（无需真实窗口） |
| `contest_parallel_test.go` | 并发度 |
| `contest_spj_test.go` | 比赛 SPJ |
| `contest_zip_test.go` | 比赛数据包往返 |
| `fileio_test.go` | 文件读写模式的运行与输出读取 |
| `gui_groups_test.go` | 分组树模型、删除分组后清空项目分组、CLI 分组管理 |
| `gui_lang_test.go` | 翻译词条完整性 |
| `gui_scroll_test.go` / `gui_sheet_test.go` / `gui_widgets_test.go` | 滚动、浮层、侧栏分割 |
| `gui_samples_test.go` | 样例页逻辑 |
| `i18n_dict_test.go` / `i18n_test.go` | 词典与语言切换 |
| `markdown_math_test.go` | 数学公式渲染 |
| `measure_linux_test.go` / `measure_units_test.go` / `memlimit_*_test.go` | 内存单位换算、限制器行为 |
| `new_features_test.go` | 新特性回归集合 |
| `project_list_test.go` | 项目列表排序/元数据 |
| `remote_test.go` | 远端命名、协议辅助 |
| `spj_test.go` | 本地 SPJ |
| `stats_test.go` | 静态检查（括号、全角） |
| `stop_test.go` | 中途停止 |
| `template_test.go` | 模板渲染、附加文件 |
| `update_install_test.go` / `update_test.go` | 版本比较、资产名 |

跑测试时如果一个跟平台相关的测试失败，先跑 `go test -v -run 那个测试` 看是环境问题还是断言问题。

---

## 24. 二次开发指南：常见改动怎么做

### 24.1 加一个 CLI 子命令

1. `main.go` 的 `cmdAlias` 加命令名与短别名；
2. `main()` 的 `switch` 加 `case "xxx": cmdXxx(args[1:])`；
3. 新建 `xxx.go`，写 `cmdXxx(args []string)`；
4. 参数解析：参考 `cmdJudge`（简单）或 `cmdConfig`（多子命令）；
5. 需要项目上下文就 `p := requireProject()`；
6. 打印用 `fmt.Printf`，失败用 `fatal(...)`，非零退出用 `otkExit(n)`；
7. `printUsage` 的中英两段都补一行；
8. 想加补全，改 `completion.go` 里的脚本常量。

### 24.2 加一个项目配置项

改 `config.go` 的 `setProjectConfig`：

1. 加 `case "新键":`，校验值；
2. 写 `props["实际存储键"] = value`；
3. 设 `msg`（给用户看的回显）；
4. 在 `showConfig` 里加展示（可选）；
5. 如果评测要用，在 `judge.go`/`measure.go` 读它；
6. 如果模板要带它，加进 `templateFromProject` 的白名单 `keep`；
7. 加测试。

注意 `props` 的键名是**实际落盘的键**，命令行的名字（`case` 的值）可以和它不同（比如 `time` → `time_limit`）。

### 24.3 加一个新判定（verdict）

1. `judge.go` 顶部加常量（如 `verdictXX`）；
2. `runJudgePoint` 的 `switch` 里加分支，注意**顺序就是优先级**；
3. `printJudgePoint` 加输出分支（颜色、文案）；
4. GUI：`gui_theme.go` 的 `verdictTone`、`gui_widgets.go` 的 `verdictBadge.set`、`gui_judge.go` 的详情显示；
5. 比赛侧：`contest_judge.go` 的判定 `switch` 与 `contest_rank.go` 的统计（如"满分题数"）；
6. 历史/导出：`history.go` 的 `firstWorstVerdict`；
7. i18n：新增文案补英文。

### 24.4 加一个 GUI 页面

1. 在 `gui_workspace.go` / `gui.go` 里决定挂在哪一层（顶层工作区 or 项目页的 `DocTabs`）；
2. 新建 `gui_xxx.go`，写 `newXxxPage(pg *projectPage) *xxxPage`，返回带 `fyne.CanvasObject` 的结构；
3. 在 `projectPage` 的标签构建处加一项；
4. 长任务用 goroutine + `fyne.Do` 回主线程；停止用原子标志；
5. 复用 `gui_widgets.go` 的 `caption`/`section`/`toolbar`/`navButton` 等，保持视觉一致。

### 24.5 加远端协议字段

1. `remote.go` 的对应结构体加字段 + `json` tag；
2. 使用处兼容"缺失即零值"（协议原则是只增不减）；
3. `PROTOCOL.md` 补字段说明；
4. `remote_test.go` 补用例。

### 24.6 改判定/测量逻辑的安全清单

- 先看 `runJudgePoint` 的判定顺序，确认新逻辑插在哪一层；
- 时间/内存的语义是"墙钟 + 峰值驻留"，不要偷偷改成 CPU 时间；
- 任何会阻塞的操作都要能被 `stopped()` 打断（50ms 轮询是现有约定）；
- 新开的 goroutine 要有退出路径（参考 `contest_judge.go` 的 `cancelWatch`，注释里专门讲了 ticker 泄漏）；
- 改完跑 `go test ./...`，尤其 `stop_test.go`、`measure_*_test.go`、`spj_test.go`。

---

## 25. 已知问题与坑（已核对代码）

下面几条是读代码时确认过的**真实行为**，不是猜测。接手时建议优先处理或至少心里有数。

### 25.1 `otk config remote ls` 会写坏配置

`cmdConfig` 的 `switch` 顺序是：

```go
case len(args) == 0:      showConfig()
case len(args) == 2:      setConfig(args[0], args[1])
case len(args) >= 2 && strings.ToLower(args[0]) == "remote":
    cmdRemoteConfig(args[1:])
```

`otk config remote ls` 是 **2 个参数**，会命中第二个分支，执行 `setConfig("remote", "ls")`——也就是把全局的默认远端地址**改成字符串 `ls`**。而 `PROTOCOL.md` 和帮助里都写着 `otk config remote ls`。

- 受影响：`otk config remote ls`（2 参数）、`otk config remote`（1 参数，落到 `default` 报用法）。
- 不受影响：`add <名> <地址>`（4 参数）、`token <名> <令牌>`（4 参数）、`rm <名>`（3 参数）。
- 修法：把 `remote` 子命令的判断提到 `len(args) == 2` 之前。

### 25.2 "文件读写"模板生成的 `io` 键引擎不认

- 内置模板（`template.go`）的 `fileio` 写的是 `"io": "file"`；
- 而引擎（`judge.go` 的 `fileIOFromProps`）、`showConfig`、`otk config io file` 读写的都是 **`io_mode`**。

结果：用 `otk init -t fileio` 建出来的项目，配置里是 `io=file`，评测时仍按标准输入输出跑。`templatePropsSummary` 也因此显示"文件读写"，与实际不符。

- 修法：模板的 `Props` 改成 `"io_mode": "file"`（`templateFromProject` 的白名单也应同步把 `io` 改成 `io_mode`），或让 `fileIOFromProps` 同时兼容两个键（不推荐，双键会长期混淆）。

### 25.3 其他容易踩的点

- **`parseIni` 没有转义**：值里不能有换行，`group` 名不能含 `|`（分组列表用 `|` 连接）。
- **`expectedExt` 优先 `.ans`**：同时存在 `.ans` 和 `.out` 时用 `.ans`，别以为改了 `.out` 就生效。
- **历史 JSON 字段名是 Go 字段名**（没有 tag），改字段名等于让旧历史"消失"（解析失败返回 nil，不报错）。
- **`normalizeOutput` 只去首尾空白**：行末空格、空行数量都会影响判定。
- **评测默认 8 线程上限**：`threads` 只影响单项目评测；比赛评测的并发由 `gui_judge_parallel` 或 `NumCPU-1` 决定，两者不是同一个开关。
- **`otk rm --soft` 会删 `.otk/`**：配置、历史、checker 全没，源码与样例还在。
- **`gui_editor_terminal` 与 `${EDITOR}`**：GUI 里"在终端中打开编辑器"和 CLI 的 `otk edit` 走的是两套路径（`gui_os.go` vs `judge.go` 的 `cmdEdit`）。
- **macOS 的 `ru_maxrss` 单位是字节**，其他 Unix 是 KB；`maxrssToMB` 已处理，自己加平台时别照抄。
- **Windows 的内存超限常常表现为崩溃**：判定里先看 `memLimitHit` 和 `bad_alloc` 再判 RE，改动时别把顺序弄反。
- **`otk init` 对已有项目是"幂等 + 不覆盖"**：想重来请先删 `.otk/` 或换目录。

---

## 26. 术语表

| 术语 | 含义 |
|---|---|
| **项目（project）** | 一个目录，含 `.otk/config`，对应一道题 |
| **项目库（registry）** | `~/.otkprofile/registry`，记录所有项目路径 |
| **样例（sample / test point）** | 项目里的 `.in` + `.out`/`.ans` 文件对 |
| **样例索引** | `.otk/samples`，记录哪些样例已入库 |
| **SPJ** | Special Judge，`checker.cpp`，自定义判定器 |
| **subtask** | 子任务，一组测试点按 `all`/`any`/`sum` 折算分数 |
| **对拍（stress）** | 用生成器 + 暴力程序反复比对正解 |
| **反例（counterexample）** | 对拍中让正解与暴力不一致的输入，存在 `.stress/` |
| **远端（remote）** | 实现了 otk-remote 协议的 OJ |
| **模拟赛（contest）** | 多题 × 多选手的一整场比赛 |
| **verdict** | 判定结果：AC/WA/TLE/MLE/RE/CE/MISSING |
| **codeName** | 目录名，源码与可执行文件的基名 |
| **Profile 目录** | `~/.otkprofile`，所有全局数据的根 |

---

## 附：建议的阅读顺序

如果你只想尽快"能改"，按这个顺序读：

1. `main.go` → 知道命令怎么分发；
2. `project.go` → 知道项目是什么、配置怎么读写；
3. `sample.go` + `registry.go` → 知道数据怎么组织；
4. `judge.go` + `measure.go` → 知道评测怎么跑（**最重要**）；
5. `checker.go` → SPJ；
6. `stress.go` → 对拍；
7. `remote.go` + `PROTOCOL.md` → 远端；
8. `contest.go` + `contest_judge.go` + `contest_rank.go` → 模拟赛；
9. `gui.go` + `gui_workspace.go` + 你要改的那个 `gui_*.go` → GUI。

每读一个文件，配合对应的 `*_test.go` 看，能最快确认"我以为的行为"和"实际的行为"是否一致。
