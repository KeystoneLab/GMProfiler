# GM Client Profiler

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **简体中文** · [Deutsch](README.de.md) · [Français](README.fr.md)

> **翻译说明：** 本页由英文原文翻译而来，尚未经过母语人士审校。如有不通顺或错误之处，请以[英文原文](README.md)为准，并欢迎在 [Issues](https://github.com/dgaplove123/GMProfiler/issues) 中告诉我们，我们会修正。

逐帧记录虚幻引擎游戏的帧时间、游戏 / 渲染 / RHI 线程、GPU、绘制调用、内存、加载和卡顿，并写成可在浏览器或编辑器中直接阅读的
HTML 报告。报告用通俗的话告诉你：游戏是否正常、问题出在哪里、应该先做什么。
无需设置、无需账号、无需联网。

![The overlay while playing](../images/zh-Hans/client-overlay.png)
<sub>场景：Lyra Starter Game，Epic Games 示例项目（不包含在本产品中）。</sub>

所有数值都读取自 `stat unit` 和引擎 CSV 性能分析器所用的同一引擎数据源，并已逐帧与它们核对（见 [精度](#精度)）。

- 引擎：Unreal Engine 5.4 ~ 5.8，Windows（Win64）。5.6.1 和 5.8.4 在编辑器、`-game` 和打包游戏中，5.4、5.5、5.7 在编辑器和
  `-game` 中与引擎数值核对过。图形：DirectX 12、DirectX 11 和 Vulkan（DirectX 11 以及 5.4 / 5.5 无法得知的内容见 [限制](#限制)）。
  在 Linux 上不编译任何代码：启用了本插件的项目，其 Linux 专用服务器仍可正常编译和运行（在 5.8.4 上与用于测量服务器的
  GM Net Profiler 一起测试）。
- 仅为开发工具：Shipping 版本中不包含本插件。它不打开任何网络端口，也不向任何地方发送任何内容。
- 可与 GM Net Profiler 同时使用（控制台前缀、快捷键和叠加层位置不同）。
- UE 5.8 及以上：AI 助手（Claude、Cursor 等 MCP 客户端）可以读取录制结果并开始录制：见 [AI 助手 (MCP, UE 5.8+)](#ai-助手-mcp-ue-58)。

## 五分钟得到第一份报告

### 1. 启用

从 Fab 安装，打开项目，在 **编辑 > 插件** 中启用 **GM Client Profiler** 并重启编辑器
（或将 `GMClientProfiler` 文件夹复制到项目的 `Plugins` 文件夹）。**运行** 按钮旁会出现 **Client** 按钮。

![The Client button next to Play](../images/zh-Hans/client-toolbar.png)

### 2. 打开性能分析器窗口

点击 **Client**（或 **工具 > GM Client Profiler > 打开性能分析器窗口**）。它会作为标签页在关卡编辑器旁打开：
左侧是选项，选项下方是报告列表，右侧是报告。

![The profiler window](../images/zh-Hans/client-window.png)

### 3. 边玩边录制

点击 **开始性能分析**，然后按 **运行**，玩你想测量的部分。录制期间按钮上会显示 **REC** 和时间，窗口中显示最近几帧的实时数值。

![Recording](../images/zh-Hans/client-recording.png)

在 *游戏画面叠加层* 中选择 **简洁** 或 **详细**，即可直接在游戏画面中看到数值：帧时间与预算的对比、是否在预算内、
以及是什么限制了帧（GPU、游戏线程……）。打开叠加层也会开始录制。

### 4. 停止并阅读报告

停止运行，点击 **停止并生成报告**。报告会在窗口中打开（与浏览器中显示的是同一个 HTML 文件）。
报告顶部回答三个问题：**是否正常、问题出在哪里、应该先做什么**。

![The report in the profiler window](../images/zh-Hans/client-report.png)
<sub>场景：Lyra Starter Game（不包含）。在编辑器中测量；最终数值请用打包的 Development 版本测量。</sub>

几秒后，报告会补上 **时间花在了哪里**，这些内容读取自一同录制的 Unreal Insights 追踪：
每次卡顿多出的时间由哪些引擎作用域占用，以及一帧的时间用在哪里。

![What took the time](../images/zh-Hans/client-report-causes.png)

### 5. 改一处，再比较

按照 **优先改进项** 改动一处，然后点击 **再次录制**（相同的地图、时长和设置），或自己沿相同路线再录一次；
按住 Ctrl 点击选中两份报告，点击 **比较所选的两份**。

![What to improve first](../images/zh-Hans/client-report-advice.png)

### 获取报告的其他方式

| 方式 | 做法 |
| --- | --- |
| 每次运行会话单独记录 | **录制每次运行会话**（性能分析器窗口或 **工具 > GM Client Profiler**）。每个 PIE 会话都会被录制，并在结束时写出报告（仅 PIE 的帧）。 |
| 游戏中 | **Ctrl+Shift+F12** 开始录制，或停止并保存报告。**Ctrl+F12** 打开游戏内菜单。 |
| 打包游戏或 `-game` | 见 [在打包游戏中](#在打包游戏中)：角落按钮、菜单，或 `-GMClientProfilerReportAfter=60 -GMClientProfilerQuit`。 |
| 控制台 | `gm.ClientProfiler.Start`，然后 `gm.ClientProfiler.Stop`（写出报告）。 |

报告写入 `<Project>/Saved/Profiling/GMClientProfiler/`，文件名为 `<时间>_<名称>_<地图>_<Game|Editor|Server>_<进程>.html`
（名称和地图仅在有时出现；地图是实际游玩的地图，在编辑器中开始且包含运行会话的录制也是如此），旁边还有 CSV 和 JSON 摘要。
每次录制都有自己的文件夹 `Captures/<时间>_..._<进程>/`，其中放着该次录制的报告、CSV、JSON 摘要、Unreal Insights 追踪和卡顿截图；
检查的页面在 `Checks/` 中。

**为录制命名**（"Boss 战，阴影低"）：在性能分析器窗口中、用 `gm.ClientProfiler.CaptureName <文本>` 或
`-GMClientProfilerName=<文本>`。名称会显示在报告顶部、文件名和报告列表中。

## 游戏内菜单

**Ctrl+F12** 会在游戏上方打开菜单（在编辑器中运行和打包游戏中都可用）：停止并保存、立即保存报告并继续录制、添加标记、
叠加层、目标帧率、Unreal Insights、最新报告。点击某一行或按其编号；Esc 关闭菜单，游戏继续运行。

![The menu in the game](../images/zh-Hans/client-menu.png)
<sub>场景：Lyra Starter Game（不包含）。</sub>

## 性能分析器窗口

- 它作为全尺寸标签页在关卡编辑器旁打开。
- 如果窗口停靠在较窄的位置，选项和列表会移到报告上方。
- 如果无法写出报告（磁盘已满、没有写入权限），窗口会说明原因和位置；录制内容会保留，**停止并生成报告** 会再试一次。
- 第一行：开始性能分析、停止并生成报告、下一批报告的名称、标记。如果上一次录制停止时没有写出报告，开始时会先询问是否写出
  （不会未经询问就丢弃任何内容；录制每次运行会话会自动写出）。
- 第二行，针对屏幕上的报告：**再次录制**、**比较所选的两份**、设为基线、与基线对比、在 Unreal Insights 中打开、在浏览器中打开、
  **生成共享用 zip**、**删除**、打开报告文件夹。
- 左侧是选项，几乎都是复选框：录制每次运行会话、叠加层、目标帧率、Unreal Insights。按项目和用户保存。
- 录制期间会显示实时行：录制时间、最近 120 帧的典型（中间）时间和最差时间、卡顿次数。这些是快速查看的实时数值，以报告为准。
- 左下方是本项目的全部报告，按时间倒序：来自编辑器、`-game` 和 `-server` 运行、`Saved/StagedBuilds` 中的打包版本，以及用
  **添加打包版本...** 添加的文件夹。每行显示名称或地图、时间、运行了什么、时长、典型 fps、卡顿，以及一个彩色圆点
  （蓝色在预算内，黄色偶尔超出预算，红色超出预算）。
  除非你选中了更早的报告，新报告写出后会立即显示。
- 列表下方是屏幕上报告的 **备注**（改了什么、路线）：保存为 `<报告>.note.txt`，并显示在列表中。
- **再次录制** 会以屏幕上报告相同的条件（地图、时长、开始时的设置）、以它为基线，在本项目的独立运行游戏中再录一次；
  对于打包版本，则改为复制启动选项。
- **比较所选的两份**（按住 Ctrl 点击两份报告）：较早的一份为基线。除了检查的数值外，比较还会把两次运行的帧工作耗时画在同一张图中，
  每帧从快到慢排序，因此时长不同的运行也能公平比较。
- **生成共享用 zip** 会把报告、摘要、CSV、备注和卡顿截图打包成一个 zip，放在报告旁边（Unreal Insights 追踪可能很大，不包含在内）。
  **删除** 会在确认后删除所选报告及这些文件。
- 右侧是所选的报告：与在浏览器中打开的是同一个 HTML 文件，所以数值完全相同。**在浏览器中打开** 会在浏览器中打开它（便于打印或分享）。
  在没有编辑器网页视图的平台上，窗口会列出报告并在浏览器中打开。
如果进程退出时还有未写入报告的帧，会先写出报告（`gm.ClientProfiler.AutoReportOnExit 1`）。

这些选项也在 **项目设置 > 插件 > GM Client Profiler** 中（**工具 > GM Client Profiler > 选项...**）。

![The options in Project Settings](../images/zh-Hans/client-settings.png)

## 在打包游戏中

除 Shipping 外的所有配置（Debug、DebugGame、Development、Test）都可用，无需任何设置：

- 游戏 **角落里的小按钮** 会提示此版本可以测量、是否正在录制，以及哪个键打开菜单。
  在编辑器中运行、使用 `-unattended` 的运行以及服务器上不显示。
- **Ctrl+F12** 打开 **菜单**（游戏显示鼠标时也可以点击角落按钮）：开始和停止录制、保存报告、添加标记、屏幕上的数值、目标帧率、
  Unreal Insights、打开最新报告或其文件夹。点击，或按行前的数字；Esc 关闭。游戏继续运行；菜单打开期间鼠标归菜单使用，关闭后照常归游戏。
- **Ctrl+Shift+F12** 不经菜单开始录制，或停止并保存报告。
- 菜单中的 **每次启动此游戏时开始录制**：此后只需启动游戏即可。正常关闭时会保存报告。菜单中的设置保存在 `Captures/` 所在文件夹的 `Options.ini` 中。
- 命令行：`-GMClientProfiler` 从启动开始录制，`-GMClientProfilerReportAfter=60 -GMClientProfilerQuit` 录制 60 秒后退出，
  `-GMClientProfilerMenu` 打开菜单，`-GMClientProfilerCornerButton=0` 隐藏按钮（`=1` 在任何地方都显示）。

报告位于打包游戏自己的文件夹 `<package>/<Game>/Saved/Profiling/GMClientProfiler/` 中。编辑器的性能分析器窗口会列出项目
`Saved/StagedBuilds` 中版本的报告；其他位置请在窗口中使用 **添加打包版本...**。

## 一览

每份报告的顶部在任何表格之前先回答三个问题：**是否正常、问题出在哪里、应该先做什么**。

- **一个词、一句话的状态**：*良好*、*偶尔超出* 或 *超出预算*，并用进度条把典型帧工作耗时与帧预算对比
  （"典型帧工作耗时 6.6 ms / 帧预算 16.7 ms（60 fps）：40%"）。
- **路径**：有经验的开发者会依次问的问题。本次录制给出的答案会被突出，没有出现的答案以小字显示，所以报告也教你问题的顺序。
  例如 *帧在预算内吗？偶尔不在* &rarr; *帧如何超出？卡顿 (6)* &rarr; *卡顿原因？资源加载* &rarr; *先做什么？在需要之前加载资源*
  （指向该建议的链接）。大部分时间超出预算的录制则会改问 *是什么拖慢了？*（GPU、游戏线程、渲染线程、RHI 线程，或不是单一部分）。
- **最重要的数值**：典型帧与 fps、最慢 1%、超出预算的比例、卡顿、看起来卡顿程度（与前一帧相差很大的帧）。
  其他摘要数值在下方点一下即可看到。

![At a glance](../images/zh-Hans/client-report-glance.png)
<sub>场景：Lyra Starter Game（不包含）。</sub>

## 优先改进项

每份报告都以根据其自身数值得出的建议开头，最重要的在前。每条建议都列出依据的数值，并说明是 **实测** 还是仅仅 **值得检查**；
在数值允许时，还会说明改进最多能带来什么（例如下一个限制会是哪个部分）。如果没有问题，会直接这样说，并给出剩余的时间。
下面的注意事项说明哪些因素可能使数值产生误导（在编辑器中测量、录制过短、录制中改了设置）。建议看不到你的代码：
改动一处，沿相同路线再录一次，然后与基线比较。JSON 摘要的 `recommendations`（固定 id）中也有相同内容。

## 时间花在了哪里（跟踪）

每次录制默认都会记录 Unreal Insights 追踪，报告写出后会立即在后台读取该追踪（几分钟的游玩只需几秒）。
随后报告会重新写出，加入 **时间花在了哪里** 部分，在相应建议下加一行（"游戏线程上自身时间最多的：`BP_Enemy_C` 3.2 ms ……"），
并在卡顿表的每一行下加上占用该次卡顿多出时间的作用域链：

- **卡顿：多出的时间在哪里**：对游玩中的每次卡顿，找出与典型帧相比额外工作最多的线程（游戏、渲染、任务线程或 GPU），
  再找出其中占大部分时间的最内层作用域。分组显示，因此像 "22 次卡顿中的 22 次：`UWorld_Tick` &rsaquo; `ConditionalCollectGarbage`"
  这样的结果会很醒目。
- **一帧的时间用在哪里**：游戏线程、渲染线程、任务线程和 GPU 通道，以最大作用域构成的树形显示，给出每帧平均值和最大的自身时间。
  GPU 通道时间只计 GPU 实际忙碌的时间（加起来等于报告的 GPU 数值）；异步计算显示在图形队列旁。
- **按工作类型**：游戏线程和任务线程各自的自身时间，分为垃圾回收和加载、动画、物理、移动、网络、AI 与导航、特效与声音、UI、
  蓝图脚本和其他，并列出各类中最大的作用域。这是按作用域名称（`ABP_...`、`CharacterMovement`、`NetDriver`、`Niagara`……）的粗略划分：
  以 Actor 或组件类命名的作用域无论做什么都计入其他。
- **最慢的 GPU 帧**：最慢的 5% GPU 帧与典型帧相比，哪些部分增加了。
名称是引擎自己的作用域名称：函数、渲染通道，以及按对象名（去掉编号）显示的 Actor 和组件 Tick（`BP_Enemy_C_3` 显示为 `BP_Enemy_C`）。
在编辑器中报告会自动更新；打包游戏无法读取追踪，所以报告会说明这一点，等在编辑器的性能分析器窗口中打开该报告（旁边有 `.utrace`）时
再读取追踪。如果只需要帧数值，可以关闭追踪（`gm.ClientProfiler.Insights 0`、`-GMClientProfilerInsights=0` 或复选框）：
追踪会给每帧增加百分之几的工作，每秒写入几 MB。JSON 摘要的 `causes` 中也有相同内容。

## 检查这里的时间花在哪里

性能分析器窗口中的 **检查这里的时间花在哪里**（游玩时；或在游戏控制台中使用 `gm.ClientProfiler.Experiment`）会在你所站的位置
逐一关闭各项并测量：

- **GPU**，游戏暂停以保持画面不变：半分辨率、动态阴影、Lumen 全局光照和反射（启用时）、半透明、后期处理、雾、云、天空大气、
  粒子、骨骼网格体、静态网格体、地形、植被、环境光遮蔽、贴花、屏幕空间反射。
- **游戏线程**，游戏保持运行：最常见的 Tick Actor 类的 Tick（玩家控制的 Pawn、控制器和游戏框架 Actor 保持开启），
  然后是最常见的组件类的 Tick。

每个开关都在两段全部开启的时段之间测量；变化是与这两段平均值的差，两段之间的差异显示为噪声。每项结束后都会全部恢复
（总共约一分钟）。结果是报告列表中的一页。关闭某项只能说明它在这里的开销，而不能说明如何降低开销，且各项开销会相互重叠。
录制期间不能进行（会混入录制）。命令行：`-GMClientProfilerExperiment=gpu|cpu|all`
（`-GMClientProfilerExperimentAfter=<秒>`，默认 10；加上 `-GMClientProfilerQuit` 则在写出页面后退出）。

![The result of a check](../images/zh-Hans/client-check.png)
<sub>场景：Lyra Starter Game（不包含）。</sub>

## Unreal Insights

性能分析器窗口中的 **录制 Unreal Insights 追踪** 默认开启（打包版本的命令行中为 `-GMClientProfilerInsights` 或 `=<通道>`）：
追踪随每次录制开始和停止，报告会读取它（见上）。`.utrace` 文件写在报告旁边，报告会给出其名称，每次卡顿和每个标记都是其中的书签。
**在 Unreal Insights 中打开** 会打开屏幕上报告的追踪。

- **录制什么**：常用通道的复选框、快速选择（轻量、常规、加载、渲染、网络）、进程的其他所有通道在 **其他通道** 下，
  以及可自由填写的列表（与 `-trace=` 一样的通道或预设）。无法录制的名称会就地列出。标为仅启动时可用的通道（内存分配）
  需要改在命令行使用 `-trace=`。
- **录制多少**：最大文件（默认 2048 MB）和最长时间。到达上限时只停止追踪，录制继续。
- **分段**：读取追踪每 MB 约需 9 MB 内存。如果开始时的可用内存不足以读取达到上限大小的追踪，追踪会分段写出
  （`trace.utrace`、`trace.part2.utrace`……），每段都小到可以读取，报告会依次读取（实测：分成 128 MB 段的 682 MB 追踪用约 1.3 GB
  内存读完；数值与同一场景单文件录制一致）。内存充足时就是一个文件。性能分析器窗口中的 **内存不足时拆分跟踪**（默认开启），
  或 `gm.ClientProfiler.InsightsPartMB`（0 = 如上，-1 = 始终一个文件，N = 每段 N MB）。两段之间的瞬间（一两帧）不在追踪中；
  在 Unreal Insights 中打开会打开第一段。
- 只精确录制所选的通道；之前的状态会在之后恢复。
- 其他人已在录制的追踪（GM Net Profiler 的、编辑器的追踪按钮、命令行中的 `-trace=`）绝不会被停止或重启。录制会改为使用它：
  卡顿作为书签加入其中，本次录制需要而该追踪未录制的通道会在录制期间打开（之后再关闭），报告从该追踪的文件中读取帧。
  报告会给出该文件名；删除报告时不会删除它。发送到追踪服务器而非文件的追踪之后无法读取。
- 在录制继续期间写出的报告（没有 `-GMClientProfilerQuit` 的 `-GMClientProfilerReportAfter`，或录制中从控制台或菜单写出的报告）
  会在录制停止时读取追踪（读取需要内存和一个 CPU 核心，会体现在仍在录制的帧中）。如果游戏先关闭了，在性能分析器窗口中打开该报告时读取。
- 追踪会给每帧增加一些开销。报告的运行设置会注明是否开启，避免误将开启和未开启的运行相比较；追踪开始的那一帧不计入数值。
- **复制为启动选项** 会复制在打包的 Development 版本或服务器中以相同方式录制的命令行。

## AI 助手 (MCP, UE 5.8+)

在 Unreal Engine 5.8 及以上版本中，AI 助手（Claude、Cursor、VS Code Copilot 等任何 MCP 客户端）可以通过引擎的
Model Context Protocol 服务器读取你的录制结果。用平常的话提问即可，例如“最近一次录制为什么卡顿？”“游戏线程上最耗时的是什么？”
“这次修改让它变差了吗？”；助手会调用下面的工具，并根据你的录制结果回答。

首次设置一次：

1. 启用 **Model Context Protocol** 插件（编辑 > 插件，Experimental），然后重启编辑器。
2. 启动其服务器：项目设置 > 插件 > Model Context Protocol > **Auto Start Server**，或使用
   `-ModelContextProtocolStartServer` 启动编辑器。地址为 `http://127.0.0.1:8000/mcp`，只接受本机连接。
3. 将助手连接到该地址。Claude Code：`claude mcp add --transport http unreal http://127.0.0.1:8000/mcp`

工具位于工具集 `GMClientProfilerToolset` 中（引擎的工具搜索会在 `list_toolsets` 中列出它）：

| 工具 | 回答的内容 |
|---|---|
| ListCaptures | 录制列表，最新的在前（按角色筛选：Editor、Game、Client、Server） |
| GetCaptureSummary | 关键数值（p50、p99、1% low、卡顿）以及附带依据的推荐修复 |
| GetHitchCauses | 按解释的卡顿数排序的原因，以及每个卡顿帧中直到增长的作用域的调用路径 |
| GetHotPaths | 每个线程中自身时间最多的作用域、调用树以及按工作类型的时间 |
| GetMetricTimeline | 任意逐帧指标（帧、线程、GPU、GC、加载、PSO、内存）随时间的变化 |
| CompareCaptures | 逐项指标的前后对比、回退判定、不可比时的警告、对比页面 |
| GetRecordingStatus, StartRecording, StopRecording | 录制 PIE（录制前助手会先询问） |

卡顿调用路径和热点路径只存在于同时录制了 Unreal Insights 追踪的录制中。

说明：

- 除录制外均为只读：工具只读取 `Saved/Profiling/GMClientProfiler` 中的报告，不更改其他任何内容。
- MCP 服务器及其端口属于 Unreal 的 Model Context Protocol 插件，只有在你启用并启动它时才会运行；GM Client Profiler
  本身不打开任何端口。除非助手发送，报告不会离开你的电脑。
- 在 5.8 上本插件依赖引擎的实验性插件 **Toolset Registry**，因此编辑器会启用它（同时启用 Python Editor Script Plugin、
  Editor Scripting Utilities 和 File Sandbox）。若要保持关闭，请从 `GMClientProfiler.uplugin` 中删除
  `GMClientProfilerCoreMCP`、`GMClientProfilerMCP` 模块和 `ToolsetRegistry` 条目。
- 仅限编辑器，仅限 Windows。UE 5.4 至 5.7 版本的插件不包含此工具集。

## 语言

编辑器菜单、性能分析器窗口和通知跟随编辑器语言。包含：英语、韩语、日语、简体中文、德语和法语。无论游戏支持哪些语言，
游戏内叠加层都使用与报告相同的语言；`gm.ClientProfiler.OverlayLanguage en`（或 `ko`）可以指定。每份 HTML 报告都在一个文件中
包含所有这些语言：右上角的按钮无需脚本即可切换，报告以写出者的语言打开（编辑器中为编辑器语言，游戏或服务器中为操作系统语言）。
CSV 和 JSON 文件始终为英语，因此脚本和 CI 在任何地方读取的键都相同。插件绝不会往游戏自己的语言列表中添加语言。

## 阅读报告

报告以一行结论（例如"在预算内"或是什么限制了帧）、关键数值和指向各部分的链接开头，然后是 **优先改进项**（最重要的三条建议全文显示，
其余点一下即可查看）、帧图表和卡顿。长表格（所有通道、所有运行设置）放在最后。由过少的帧（少于 100 / 1000）得出的最慢 1% / 0.1%
数值会以灰色显示并加以说明。然后：

- **运行设置**（接近末尾；顶部有一行说明是否有改动）：影响数值的设置在录制开始时的值：帧率限制、垂直同步、游戏视口大小、
  屏幕百分比、动态分辨率、抗锯齿 / 超分辨率方式、所有可扩展性组、全局光照和反射方式、虚拟阴影贴图、Nanite、光线追踪。
  未改变且值相同的相邻设置合并为一行。录制期间的每次改动都会连同时间和帧（首次看到它的那一帧的末尾）一起列出，并在顶部的警告中注明，
  因为改动前后的数值无法比较。
  在录制开始一秒内稳定下来的值（游戏启动时应用自己的设置）视为起始值。录制开始时尚不存在的设置（还没有游戏视口或网络驱动）
  以其首次出现时的值和时间列出；出现或消失不算改动。第三方超分辨率（DLSS、FSR、XeSS）不列出：它们插件的控制台变量因版本而异。
  JSON 摘要的 `settings` 中有相同的列表，每项都有固定的 `id`（控制台变量名）。
- **帧工作耗时**：帧时间减去引擎刻意等待的时间（帧率上限；垂直同步不单独区分），与由 `gm.ClientProfiler.TargetFPS`（默认 60）
  得出的预算比较。显示有多少帧超出预算，以及哪个部分（游戏线程、渲染线程、RHI 线程或 GPU）是限制。
- **卡顿**：所有长于 `HitchMultiplier` x 预算的帧，每一条都用文字说明比典型值增加最多的部分（"GPU：比平常多 76.6 ms，晚 4 帧报告"）。
  由于引擎会延迟几帧报告某些部分，每次卡顿下都可以展开所测延迟范围内各行的所有部分的数值：游戏线程在卡顿行 N，
  渲染和 RHI 线程在 N .. N+4，GPU 在 N .. N+6。然后是卡顿紧接着之后的情况（垃圾回收、同步加载、异步加载刷新、地图加载）。
  离录制结束太近、窗口不完整的卡顿标有 `*`。
  表格上方的 **这些卡顿的共同点** 按同时记录到的内容统计游玩中的卡顿：*实测* 原因（卡顿帧中的垃圾回收时间及其占这些卡顿时间的比例、
  同步包加载、异步加载刷新、UE 5.8+ 上的缓慢着色器管线（PSO）创建）和当时只是正在进行的 *线索*（进行中的 PSO 编译，以及它在其他所有帧中
  也在进行的比例、异步加载），另外还有什么都没记录到的卡顿数，以及比典型值增加最多的部分。一次卡顿会计入所有适用的行；
  线索值得检查，但不是证据。JSON 摘要的 `hitchCauses`（固定 id）中也有相同内容。
  **Unreal Insights**：每次卡顿（和每个标记）也会作为书签写入同时录制的 Insights 追踪
  （`-trace=default`，或控制台中的 `trace.start`）。报告会说明有多少次卡顿加了书签、在哪个追踪文件中（仅文件名，不含文件夹），
  这样你就可以打开追踪并直接跳转。没有追踪时会告诉你如何录制。

  ![Hitches](../images/zh-Hans/client-report-hitches.png)

- **哪些位置帧慢**：把游玩最多的地图从上方俯视并切成格子（长边约 32 格，每格至少 1 m）。每个格子按从那里渲染的帧的典型帧工作耗时
  （中间值）着色：色相表示与预算的比较（75%、100%、150% 以内，以及更多），深浅表示它在本次录制最快和最慢格子之间的位置，
  因此即使全部在预算内，较慢的区域也会显现出来。卡顿是红点，路线是灰线，并列出最慢的五个格子及可粘贴到编辑器中的坐标。
  一帧的时间属于报告它的那一行的前一帧，所以放在那一帧摄像机所在的位置。需要本地玩家（专用服务器上不可用）；少于 10 帧的格子留空。
- **以相同条件再次录制**：以相同地图、大致相同时长、本次录制开始时的设置、并以本报告为基线进行录制的启动选项
  （性能分析器窗口中的再次录制会为本项目运行它们）。游戏自己应用的设置（选项菜单、保存的用户设置）可能会覆盖它们。
- **术语说明**（末尾）：用通俗的话解释报告中的所有统计和术语。
- **标记**：用 `gm.ClientProfiler.Marker <文本>` 添加的标签。
- **通道**（折叠）：每个通道的平均、典型（P50）、偏高（95% 的帧不超过该值，P95）、少见偏高（99%，P99）和峰值，
  以及它测量什么、读取自哪个引擎数据源。
- **整个会话**：整个运行期间按时间段的趋势（也包括超出内存中历史的部分），例如每分钟内存增长。每条线在没有地图加载的最长时段内拟合
  （加载会让内存阶跃变化，那不是增长）；该时段至少需要 2 分钟。稳定增长（R² 至少 0.5；内存至少 1% 且 4 MB，时间至少 5% 且 0.5 ms；
  在该时段的每个四分之一中都在上升，因此单次阶跃不算）也会在报告顶部显示为 **…… 持续增长**。

地图加载、预热时段（`-GMClientProfilerWarmup=<秒>`）以及录制期间性能分析器自己写出报告的帧（菜单、`ExportHtml`）会显示出来，
但不计入预算、卡顿和低值数值。
卡顿和标记处会添加 Unreal Insights 书签，因此可以在这些帧打开同时录制的追踪。

## 通道

| 通道 | 含义 | 引擎数据源 |
| --- | --- | --- |
| Frame | 实际帧时间，包含帧率限制器的等待 | `FApp::GetCurrentTime() - GetLastTime()`，与 `stat unit` Frame 相同的原始值 |
| Frame (work) | Frame 减去引擎刻意等待的时间 | Frame - `FApp::GetIdleTime()` |
| Idle (limiter) | 因 `t.MaxFPS` 或固定时间步长而休眠的时间 | `FApp::GetIdleTime()` |
| Game thread | 游戏线程忙碌时间 | `GGameThreadTime`（`stat unit` Game） |
| Render thread | 渲染线程忙碌时间 | `GRenderThreadTime`（`stat unit` Draw） |
| RHI thread | RHI 线程忙碌时间（有单独 RHI 线程时） | `GRHIThreadTime`（`stat unit` RHIT） |
| GPU | 每个 GPU 帧的 GPU 忙碌时间，每帧恰好一次且按顺序 | 引擎的 GPU 帧时间历史，即 `stat unit` GPU 背后的值 |
| Draw calls / Primitives | 最近一帧的绘制调用和三角形数 | `GNumDrawCallsRHI` / `GNumPrimitivesDrawnRHI`（CSV `RHI/DrawCalls`） |
| Dynamic resolution | 该帧的主屏幕百分比（仅在启用动态分辨率时） | 与 CSV `DynamicResolutionPercentage` 相同的调用和位置 |
| Memory (physical / committed), System memory free | 进程工作集和已提交内存、可用物理内存 | 引擎每帧的内存快照 |
| GC, Sync package loads, Async load flushes, Map load | 帧内的垃圾回收时间和加载事件 | 引擎委托 |
| PSO compiles in progress | 在后台编译或等待中的着色器管线（PSO）：PSO 预缓存和已记录的管线缓存 | `PipelineStateCache::NumActivePrecacheRequests()` + `GetNumActivePipelinePrecompileTasks()` |
| Slow PSO creations | 渲染器立即需要、但耗时超过 `r.PSO.RuntimeCreationHitchThreshold`（20 ms）的 PSO。UE 5.8+；更早的引擎不公开该计数器，因此显示为未测量 | `PipelineStateCache::GetPSORuntimeCreationStats()`（CSV `PSO/GraphicsPSOHitch` + `PSO/ComputePSOHitch`） |
| Camera X / Y / Z | 帧结束时的摄像机位置（cm），用于 CSV 和"哪些位置帧慢"；无统计 | 第一个本地玩家：摄像机管理器，否则 Pawn，否则视点 |
| Profiler overhead | 性能分析器自身在该帧中花费的时间（通常远低于 0.05 ms） | 围绕自身采样测量 |

其中一些值由引擎异步产生，所以一行中显示的是更早某帧的值。在 UE 5.6 和 5.8 上用单帧负载峰值测量：渲染和 RHI 线程 2-4 帧，
绘制调用和图元 3-4 帧，GPU 约 5 帧（4-6），GPU 导致的卡顿的 GPU 开销为 1-3 帧。`stat unit` 和 `stat RHI` 也有同样的延迟；
平均值和典型 / 偏高值不受影响，卡顿表会为每个部分向后看足够多的行。
动态分辨率与引擎 CSV 一样，写在选定它的那一帧的行中。

## 控制台命令和变量

| 命令 | |
| --- | --- |
| `gm.ClientProfiler.Start` | 开始逐帧录制 |
| `gm.ClientProfiler.Stop` | 停止并写出 HTML 报告 |
| `gm.ClientProfiler.Menu` | 打开或关闭游戏内菜单 |
| `gm.ClientProfiler.Report [frames]` | 将所有通道的统计输出到日志 |
| `gm.ClientProfiler.ExportHtml [path]` / `ExportCsv [path]` | 写出报告 / 所有已存储的帧 |
| `gm.ClientProfiler.Marker <text>` | 在此帧添加带标签的标记 |
| `gm.ClientProfiler.Experiment [gpu\|cpu\|all]` / `ExperimentCancel` | 通过逐一关闭检查这里的时间花在哪里（见上）/ 停止 |
| `gm.ClientProfiler.CaptureName <text>` | 为下一批报告命名（也可用 `-GMClientProfilerName=<text>`） |

| 变量 | 默认值 | |
| --- | --- | --- |
| `gm.ClientProfiler.TargetFPS` | 60 | 决定预算的目标帧率（30、60、90、120……） |
| `gm.ClientProfiler.HitchMultiplier` | 2 | 长于预算这么多倍的帧即为卡顿 |
| `gm.ClientProfiler.WarmupSeconds` | 0 | 开始的若干秒不计入预算和卡顿数值 |
| `gm.ClientProfiler.BufferFrames` | 216000 | 一份报告最多涵盖的帧数，保留最新的（60 fps 下一小时；更早的帧仍计入整个会话）。内存随录制增长：每帧 (通道数 + 2) x 8 字节，60 fps 一小时约 45 MB |
| `gm.ClientProfiler.Overlay` | 0 | 0 关闭，1 简洁，2 详细。打开时如果没有在录制则开始录制；之后停止的录制保持停止 |
| `gm.ClientProfiler.MenuKey` / `RecordKey` | Ctrl+F12 / Ctrl+Shift+F12 | 快捷键：菜单；开始 / 停止并保存 |
| `gm.ClientProfiler.OverlayKey` / `OverlayReportKey` | （无） | 快捷键：切换叠加层；不停止而保存报告 |
| `gm.ClientProfiler.CornerButton` | -1 | 角落按钮：-1 = 在非无人值守运行的游戏中，0 = 从不，1 = 在编辑器中运行时也显示 |
| `gm.ClientProfiler.OverlayScale` | 1 | 在游戏 UI 缩放基础上的叠加层大小（0.5-4）。为 1 时文字绝不会小于 1:1 像素，也绝不超出视口 |
| `gm.ClientProfiler.OverlayLanguage` | （空） | 叠加层语言（`en`、`ko`）；为空则与报告相同 |
| `gm.ClientProfiler.HitchScreenshots` | 0 | 1 = 每次卡顿后截图（每 5 秒最多一张，每个会话 50 张） |
| `gm.ClientProfiler.Insights` | 1 | 1 = 每次录制都录制 Unreal Insights 追踪并为报告读取；0 = 不录制追踪 |
| `gm.ClientProfiler.InsightsChannels` / `InsightsExtra` | cpu,gpu,frame,log,bookmark,region /（空） | 追踪录制的内容 |
| `gm.ClientProfiler.InsightsMaxMB` / `InsightsMaxSeconds` | 2048 / 0 | 追踪在此大小 / 时间时停止（0 = 不限） |
| `gm.ClientProfiler.InsightsNamedEvents` | 0 | 1 = 同时将每个 stat 作用域录制为命名事件 |
| `gm.ClientProfiler.InsightsPartMB` | 0 | 追踪分段：0 = 仅当可用内存无法读取整个追踪时，-1 = 始终一个文件，N = 每段 N MB |
| `gm.ClientProfiler.RecordPIE` | 0 | 与录制每次运行会话相同 |
| `gm.ClientProfiler.AutoReportOnExit` | 1 | 进程退出时写出未写入报告的帧 |

## 命令行和 CI

| 参数 | |
| --- | --- |
| `-GMClientProfiler` | 启动时开始录制 |
| `-GMClientProfilerReportAfter=<seconds>` | 启动后这么多秒写出报告（隐含录制） |
| `-GMClientProfilerQuit` | 写出该报告后退出 |
| `-GMClientProfilerCI` | 同时写出 JSON 摘要并判定；与 `-Quit` 一起时退出码为 0（通过）或 1（失败） |
| | 与 `-Quit` 一起时，退出码 2 表示无法写出报告文件（无结果） |
| `-GMClientProfilerMaxOverBudget=<percent>` | 超出预算帧的 CI 上限（默认 5） |
| `-GMClientProfilerMaxHitches=<count>` | 卡顿的 CI 上限（默认 0） |
| `-GMClientProfilerBaseline=<report .json or .html>` | 与之前的报告比较；在 CI 模式下性能退化会使运行失败 |
| `-GMClientProfilerMaxRegression=<percent>` | 检查的数值可以比基线差多少（默认 10） |
| `-GMClientProfilerMaxMemoryGrowth=<MB per minute>` | CI：内存持续增长快于此值时失败（需要 2 分钟没有地图加载的游玩，否则以未检查判为失败） |
| `-GMClientProfilerWarmup=<seconds>` | 开始的若干秒不计入判定 |
| `-GMClientProfilerInsights[=<channels>]` | 随录制一起录制 Unreal Insights 追踪（`=0`：不录制；还有 `InsightsMaxMB=`、`InsightsMaxSeconds=`、`InsightsNamedEvents=`） |
| `-GMClientProfilerExperiment=<gpu\|cpu\|all>` | 运行时间开销检查（`ExperimentAfter=<s>`，默认 10；与 `-GMClientProfilerQuit` 一起时写出页面后退出） |
| `-GMClientProfilerOverlay=<1|2>` | 从一开始就显示叠加层 |
| `-GMClientProfilerMenu` / `-GMClientProfilerCornerButton=<0|1>` | 启动时打开菜单 / 隐藏或显示角落按钮 |
| `-GMClientProfilerScreenshot` | 随报告保存游戏窗口的引擎截图 |

构建流水线中的性能关卡示例：

```
UnrealEditor.exe MyGame.uproject /Game/Maps/Benchmark -game -GMClientProfilerReportAfter=120 ^
  -GMClientProfilerQuit -GMClientProfilerCI -GMClientProfilerWarmup=15 -GMClientProfilerMaxOverBudget=2
```

`-CI`、`-Max*` 和 `-Quit` 需要 `-ReportAfter`；没有它时会被忽略，日志中会说明。

在 CI 模式下，日志中性能分析器的最后一行说明一切，例如
`[GM Client Profiler] FAIL: 7.20% of frames over budget (max 5.00%) | report: C:\...\20260101_...html`。

使用 `-Quit` 时会先写出报告，然后引擎关闭。在驱动着色器缓存对该游戏仍为空的机器上（首次运行），引擎会在进程结束前完成所有仍在
预缓存的 PSO，可能需要几分钟；没有本插件也会这样。日志会说明还剩多少。请给 CI 步骤足够的时间，或事先运行一次游戏。

### 与基线比较

每份报告都会在旁边写出 JSON 摘要，所以任何之前的报告都可以作为基线。用 `-GMClientProfilerBaseline=<路径>`、
`gm.ClientProfiler.Baseline <路径>`，或性能分析器窗口中的 **设为基线**（为项目记住）来设定。之后每份新报告都会有 **与基线对比** 部分，
JSON 中有 `baseline` 对象。数值只使用游玩行（不含地图加载、预热和写报告）；越低越好：

| 数值 | 是否检查 |
| --- | --- |
| 帧工作耗时，典型（中位数） | 是 |
| 帧时间，99% 以内（P99） | 是 |
| 最慢 1% 帧的平均值（1% low） | 是 |
| 每分钟游玩的卡顿次数 | 是，当每分钟增加至少 0.5 次 **并且** 比按基线比率预测的多出至少 3 次时（这样短运行中的一两次卡顿不会导致失败） |
| 超出预算的帧 | 仅显示（是比例，短运行波动很大） |

检查的数值比基线差超过 `MaxRegression` 百分比（默认 10）即为性能退化；在 CI 模式下会使运行失败（退出码 1），无法读取基线时也会失败。
该部分还会列出两次运行的差异（地图、版本、引擎、预算、开始时的运行设置、运行中改动的设置），因为这样的比较可能不公平。
**与基线对比** 将屏幕上的报告与基线比较；**比较所选的两份** 比较任意两份已写出的报告。比较还会画出两次运行的帧工作耗时，
所有游玩帧从快到慢排序。两次运行请使用相同的地图、路线和时长：短运行噪声大，请给关卡足够的游玩时间。

## 从游戏代码添加标记

本插件不包含在 Shipping 版本中，所以游戏代码不能直接链接它。通过控制台添加标记在所有配置中都可用，且无需模块依赖
（在 Shipping 中该命令只是不存在）：

```cpp
#include "HAL/IConsoleManager.h"

#if !UE_BUILD_SHIPPING
IConsoleManager::Get().ProcessUserConsoleInput(TEXT("gm.ClientProfiler.Marker Boss fight starts"), *GLog, nullptr);
#endif
```

## 精度

本插件不做任何估算：它在引擎产生数值的地方读取引擎自己的值。
已与同一会话中运行的引擎 CSV 性能分析器逐帧核对，场景包括空关卡、屏幕上有数千个物体的压力场景，以及 Lyra 的实际游玩
（5.8，以及用 Epic Games 启动器引擎打包的 5.6）：

- 游戏、渲染和 RHI 线程时间及内存：同一帧中数值相同。
- 绘制调用和图元：每一行都等于引擎 CSV 在其 0-4 行内记录的某个值（两者在不同时刻读取同一个异步发布的计数器）。
- GPU：每个 GPU 帧按顺序记录一次，已与独立读取引擎 GPU 帧历史的工具核对。
  （引擎自己的 CSV 每帧重新读取一个值，所以会重复某些 GPU 帧并遗漏其他帧；在 5.6 上它还可能把某帧的绘制调用写成 0。）
- 帧时间：通常与 CSV 性能分析器自己的帧计时器相差几微秒以内（打包的 Lyra 5.6 游玩：中位数 8 us，98% 的帧在 0.1 ms 以内），
  会话中没有漂移。两个计时器切分帧的位置略有不同，所以卡顿旁的某一帧可能与相邻帧交换几毫秒；累计和保持在 1 ms 以内。
- 除 DirectX 12 外，DirectX 11 和 Vulkan 也一样（5.8 编辑器游戏和打包的 Lyra 5.6 游戏）：游戏、渲染和 RHI 线程、内存和绘制调用同上；
  每个 GPU 帧按顺序一次（DirectX 11 下 16977 / 16977，Vulkan 下 6275 / 6275）。
- 时间花在了哪里：GPU 通道时间加起来等于报告的 GPU 时间（5.8 上 5.55 对 5.60 ms，Lumen 在异步计算上运行的 5.6 上 7.85 对 7.93 ms）。
  能够点名故意制造的已知问题：25 ms 的 Actor Tick（它造成的每次卡顿都归到它身上）、垃圾回收、占满带宽的 Actor 类
  （`Tools/check_recommendations.ps1`）。检查从另一面给出相同答案：关闭该 Actor 的 Tick 节省 25.3 ms，关闭云节省的正是追踪为其通道测得的时间
  （1.34 对 1.32 ms）（`Tools/check_experiment.ps1`）。

## 限制

- UE 5.8 引擎问题：录制了 Unreal Insights `cpu` 通道的打包 Development 或 Test 游戏、客户端或服务器在关闭时，即使已正常关闭并写出所有文件，
  退出码也是 777003 而不是 0（在全局析构阶段引擎对线程追踪缓冲区的检查；引擎自己的 `-trace=cpu` 也一样；在 5.8.4 上确认，5.6.1 未确认）。
  当本性能分析器打开了该通道时，进程会在引擎关闭后以自己的退出码结束：0，或在 CI 模式下使用 `-GMClientProfilerQuit` 时为 1 / 2。
  由其他人开始的追踪（`-trace=cpu`）仍以 777003 结束；本性能分析器不会更改它未追踪的进程（包括 commandlet）的退出。
- 读取追踪给出的是引擎记录的作用域名称：一个作用域内没有自己作用域的开销（从 Tick 调用的长蓝图函数）会显示为该 Tick；
  `InsightsNamedEvents` 会加入每个 stat 作用域（更详细，开销更大）。追踪在 `InsightsMaxMB`（2048 MB，几分钟的游玩）时停止：之后的卡顿会显示
  "不在追踪中"。读取追踪需要约其大小 8 到 9 倍的可用内存（实测：1346 MB 的追踪在读取时占用 10.7 GB，之后释放）；开始时可用内存较少时
  追踪会分段写出（见 Unreal Insights），若届时连一段都无法读取，就不读取，报告会说明（在性能分析器窗口中再次打开会重试）。
- 读取追踪期间，引擎的 `LogTraceServices` 日志会被静音（UE 5.6 会把几微秒顺序错乱的 GPU 时间戳记录为错误并自行修正；遇到日志错误就失败的
  流水线会在每次录制时失败）。之后会恢复到启动时的级别。
- 检查会在运行中的游戏里关闭某些东西：被其他东西依赖的功能（云和天空大气）会显示两者的开销，Tick 关闭期间游戏逻辑的行为可能不同。
- 垂直同步等待包含在 Frame 中，不单独显示。
- 渲染和 RHI 线程时间（与 `stat unit` 相同）仍包含这些线程等待 GPU 的时间。因此结论和建议会先检查 GPU，再检查 RHI 线程，然后才是为它们
  提供工作的线程；可以暂时降低 `r.ScreenPercentage` 来确认是否受 GPU 限制。
- DirectX 11：引擎从一帧结束到下一帧结束计量 GPU（包含空闲时间），而 GPU 落后时驱动会阻塞渲染和 RHI 线程，所以不论限制是什么，
  三者都与帧长差不多（在 5.8 上依次对每个施加负载测量；5.6 计量 GPU 的方式相同）。游戏线程时间仍然准确。此时结论会说
  "渲染线程、RHI 线程或 GPU"而不是去猜，也绝不会凭这些时间把卡顿归到三者之一。
  有追踪时（默认开启），报告会找出是哪一个：追踪中的 GPU 通道是其实际工作（不含空闲或在呈现处等待的时间），一旦排除了 GPU，
  渲染和 RHI 线程时间中就不再包含等待 GPU 的时间。依次施加负载测量（5.8）：追踪正确点名了渲染线程、RHI 线程和 GPU；GPU 通道为 9.8-12.1 ms，
  同一场景中 DirectX 12 测得的 GPU 工作为 9.2-10.1 ms。没有追踪时，建议会说明如何查明（DirectX 12，或 `r.ScreenPercentage`）。
  数值本身仍与 `stat unit` 相同。
- Vulkan：在某些帧中引擎不发布新的渲染线程时间（编译管线期间约四分之一的帧中出现）；这些行留空，而不是重复上一个值。
- 同时安装了 GM Net Profiler 时，每个产品的 Profiler overhead 通道只显示自己的开销；总开销是两者之和（Lyra 5.8 实测：每帧约 7 + 6 us）。
  两者读取的帧数值完全相同。
- UE 5.4 和 5.5：这些引擎的追踪中没有 GPU 通道，所以 *时间花在了哪里* 中没有 GPU 部分；在 DirectX 11 下渲染一侧无法与 GPU 分开
  （报告显示 *未测量*）。在 Vulkan 下这些引擎只在少数帧中发布 GPU 时间；此时报告将 GPU 显示为未测量，并说明可以尝试什么
  （`-dx12`；在 5.4 上还可以用 `r.Vulkan.UseCmdBufferTimingForGPUTime=1`）。
- 在专用服务器上或使用 `-nullrhi` 时，渲染相关通道没有数据（引擎只在绘制视口时计算它们）。服务器请使用 GM Net Profiler。
