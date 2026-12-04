# GM Net Profiler

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **简体中文** · [Deutsch](README.de.md) · [Français](README.fr.md)

> **翻译说明：** 本页由英文原文翻译而来，尚未经过母语人士审校。如有不通顺或错误之处，请以[英文原文](README.md)为准，并欢迎在 [Issues](https://github.com/KeystoneLab/GMProfiler/issues) 中告诉我们，我们会修正。

虚幻引擎多人游戏的服务器 Tick 开销和网络流量：拆分为网络接收、Actor Tick 和网络发送的 World Tick，每帧的字节和数据包、丢包、往返时间，
以及哪些连接用尽了带宽。在服务器（或客户端）上逐帧记录，并写成 HTML 报告。无需设置、无需账号、无需额外端口。

![A listen server with two clients, the overlay on the server's window](../images/zh-Hans/net-overlay.png)
<sub>场景：Lyra Starter Game，Epic Games 示例项目（不包含在本产品中）。</sub>

所有数值都读取自引擎自己的计数器（`UNetDriver`、`UNetConnection`、World Tick 委托），并通过比较一方发送的与另一方接收的进行了核对
（见 [精度](#精度)）。

- 引擎：Unreal Engine 5.4 ~ 5.8，Windows（Win64）服务器和客户端。在 5.6.1 和 5.8.4 上核对过（见下），在 5.4、5.5、5.7 上用从编辑器运行的
  服务器和客户端核对过。使用通用复制，不依赖特定的网络系统。
  - 打包的专用服务器（`<Game>Server.exe`）：在 5.8.4 上测试。
  - Linux：只测试了 **5.8.4** 的打包 **专用服务器**（WSL 2 中的 Ubuntu 26.04，Windows 客户端）。未测试 Linux 游戏客户端和其他引擎版本的
    Linux 服务器。打包的服务器不会读取自己的追踪；请把报告文件夹复制到 Windows，在编辑器中打开报告（报告中会这样提示）。
  - 5.6.1：用编辑器二进制文件运行的专用服务器（`UnrealEditor <Project>.uproject <Map> -server`）和打包的监听服务器。
    在那里没有编译打包的专用服务器：那需要从源码编译的引擎（见下）。
- 仅为开发工具：Shipping 版本中不包含。不打开端口，也不向任何地方发送任何内容；专用服务器在本地录制并把报告写到磁盘。
- 可与 GM Client Profiler 同时使用（控制台前缀、快捷键和叠加层位置不同）。
- UE 5.8 及以上：AI 助手（Claude、Cursor 等 MCP 客户端）可以读取录制结果并估算每月服务器费用：见 [AI 助手 (MCP, UE 5.8+)](#ai-助手-mcp-ue-58)。

## 五分钟得到第一份报告

### 在编辑器中（监听服务器或客户端，在编辑器中运行）

1. 从 Fab 安装，打开项目，在 **编辑 > 插件** 中启用 **GM Net Profiler** 并重启编辑器
   （或将 `GMNetProfiler` 文件夹复制到项目的 `Plugins` 文件夹）。**运行** 按钮旁会出现 **Net** 按钮。
2. 点击 **Net**（或 **工具 > GM Net Profiler > 打开性能分析器窗口**）。

   ![The profiler window](../images/zh-Hans/net-window.png)

3. 把运行选项设为联网模式（例如 2 名或更多玩家的 **以监听服务器运行**），点击 **开始性能分析**，然后 **运行**。
   在单进程 PIE 中只跟随服务器世界；其叠加层（右上角）显示在服务器的窗口上。
4. 停止运行，点击 **停止并生成报告**。报告会出现在窗口中：服务器的 Tick 是否在预算内、每名玩家增加多少、每名玩家发送多少，以及应该先做什么。

   ![The report in the profiler window](../images/zh-Hans/net-report.png)
   <sub>场景：Lyra Starter Game（不包含）。在编辑器中测量；最终数值请用打包的 Development 版本测量。</sub>

### 在专用服务器上

在服务器命令行中加上 `-GMNetProfilerReportAfter=300 -GMNetProfilerQuit`。它会录制五分钟，把报告写到
`<Project>/Saved/Profiling/GMNetProfiler/Captures/<时间>_..._<进程>/`（每次录制一个文件夹，追踪也在其中）并退出。若要让服务器继续运行，去掉 `-Quit`；只用 `-GMNetProfiler` 则一直录制到你写出报告为止。
请在编辑器的性能分析器窗口中打开报告（它会列出同一项目中用 `-server` 运行的服务器、`Saved/StagedBuilds` 中的版本，以及用
**添加打包版本...** 添加的文件夹中的报告）。

打包的专用服务器是 Server 目标，虚幻引擎只能用从源码编译的引擎来编译它（Epic Games 启动器引擎不行）：把 `GMNetProfiler` 文件夹复制到
项目的 `Plugins` 文件夹，用该引擎打包服务器。如果没有这样的引擎，就用编辑器二进制文件加 `-server` 运行服务器（参数相同）：
它的流量数值与打包服务器一致，CPU 时间更长（见 [精度](#精度)）。

### 其他方式

性能分析器窗口中的 **录制每次运行会话**、游戏中按 **Ctrl+Shift+F11** 开始录制或停止并保存、**Ctrl+F11** 打开游戏内菜单，
以及控制台中的 `gm.NetProfiler.Start` / `gm.NetProfiler.Stop`。
如果服务器在仍有未写入报告的帧时正常关闭，会先写出报告。
用 `-GMNetProfilerName=<文本>` 或 `gm.NetProfiler.CaptureName` 为录制命名。性能分析器窗口（带地图、时长和卡顿的列表、备注、再次录制、
比较两份报告、共享用 zip、删除）的用法与 [GM Client Profiler](../GMClientProfiler/README.zh-Hans.md#性能分析器窗口) 相同。

![The network part of a report](../images/zh-Hans/net-report-network.png)
<sub>场景：Lyra Starter Game（不包含）。</sub>

## 在打包游戏中

除 Shipping 外的所有配置（Debug、DebugGame、Development、Test）都可用，无需任何设置：

- 游戏 **角落里的小按钮** 会提示此版本可以测量、是否正在录制，以及哪个键打开菜单。在编辑器中运行和使用 `-unattended` 的运行中不显示。
  专用服务器没有画面：请使用其命令行（见上）。
- **Ctrl+F11** 打开 **菜单**（游戏显示鼠标时也可以点击角落按钮）：开始和停止录制、保存报告、添加标记、屏幕上的数值、目标帧率、
  Unreal Insights、打开最新报告或其文件夹。点击，或按行前的数字；Esc 关闭。游戏继续运行；菜单打开期间鼠标归菜单使用，关闭后照常归游戏。
- **Ctrl+Shift+F11** 不经菜单开始录制，或停止并保存报告。
- 菜单中的 **每次启动此游戏时开始录制**：此后只需启动游戏即可。正常关闭时会保存报告。菜单中的设置保存在 `Captures/` 所在文件夹的 `Options.ini` 中。
- 命令行：`-GMNetProfiler` 从启动开始录制，`-GMNetProfilerReportAfter=60 -GMNetProfilerQuit` 录制 60 秒后退出，
  `-GMNetProfilerMenu` 打开菜单，`-GMNetProfilerCornerButton=0` 隐藏按钮（`=1` 在任何地方都显示）。

报告位于打包游戏自己的文件夹 `<package>/<Game>/Saved/Profiling/GMNetProfiler/` 中。编辑器的性能分析器窗口会列出项目
`Saved/StagedBuilds` 中版本的报告；其他位置请在窗口中使用 **添加打包版本...**。

## 一览

每份报告的顶部在任何表格之前先回答三个问题：**是否正常、问题出在哪里、应该先做什么**。在专用服务器上，它说的是 Tick 和 Tick 预算，
而不是帧和 fps。

- **一个词、一句话的状态**：*余量充足*、*偶尔超出* 或 *超出预算*，并用进度条把典型 Tick 工作与 Tick 预算对比
  （"典型 Tick 工作 4.4 ms / Tick 预算 33.3 ms（30 Hz）：13%"）。
- **路径**：有经验的开发者会依次问的问题，本次录制给出的答案会被突出，没有出现的答案以小字显示：*Tick 在预算内吗？* &rarr;
  *还有多少余量？* 或 *Tick 如何超出？* &rarr; *先做什么？*（指向该建议的链接）。
- **最重要的数值**：典型 Tick 工作、最慢 1% 的 Tick、超出预算的比例、卡顿，以及根据服务器自己的数据得出的 World Tick 的
  **每名玩家增加**（并估算预算内能容纳多少玩家：从测得的最多玩家数延伸的直线，仅在测得 2 名或更多玩家时显示，且最多到测得人数的 4 倍）、
  **每名玩家发送**，以及 **没人看到的工作**（见下）。其他摘要数值点一下即可看到。

![At a glance](../images/zh-Hans/net-report-glance.png)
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
- **各连接的复制对象**（追踪的网络部分）：对每个连接，哪些类和哪些具体对象占据了发送的数据（Actor 连同其组件和子对象一起计算），
  以及最繁忙的一秒被什么占据。追踪统计的是数据包内容；网络部分中引擎的字节数还包含每个数据包的 UDP/IP 头。

名称是引擎自己的作用域名称：函数、渲染通道，以及按对象名（去掉编号）显示的 Actor 和组件 Tick（`BP_Enemy_C_3` 显示为 `BP_Enemy_C`）。
在编辑器中报告会自动更新；打包游戏无法读取追踪，所以报告会说明这一点，等在编辑器的性能分析器窗口中打开该报告（旁边有 `.utrace`）时
再读取追踪。如果只需要帧数值，可以关闭追踪（`gm.NetProfiler.Insights 0`、`-GMNetProfilerInsights=0` 或复选框）：
追踪会给每帧增加百分之几的工作，每秒写入几 MB。JSON 摘要的 `causes` 中也有相同内容。

## 服务器上没人看到的工作

专用服务器既没有画面也没有声音。引擎已经在服务器上跳过了通过常规函数启动的内容：声音（`UGameplayStatics`）、通过库生成的
Niagara 和 Cascade 系统、Niagara 激活、Cascade 更新、布料、控件组件和骨骼网格体物理（除非某个设置重新打开）。仍在运行的、
也就是 **服务器上没人看到的工作** 部分（仅限专用服务器世界）所显示的：

- **动画**：服务器对其动画进行了 Tick 的骨骼网格体，在 Actor Tick 之后立即精确计数（`PoseTickedThisFrame`），按 Actor 类和组件，
  并附上其 `Visibility Based Anim Tick Option`：`AlwaysTickPoseAndRefreshBones` 每个 Tick 都播放动画并计算所有骨骼，
  `AlwaysTickPose`（每个 `ACharacter` 的默认值）每个 Tick 播放动画，`OnlyTickMontages...` 仅在播放蒙太奇时，`OnlyTickPoseWhenRendered`
  在服务器上从不。在 Lyra 5.8 中测量（打包专用服务器，L_Expanse）：动画每个 Tick 占用服务器游戏线程约 1.2 ms，约为其工作的 28%。
  在服务器需要姿势的地方请保留（针对骨骼的命中检测、玩法插槽、动画图的根运动、驱动玩法的通知）。
- 服务器世界中的 **特效和声音组件**（Niagara、Cascade、音频、贴花、控件）：有多少个存在并进行了 Tick、在服务器上更新的 Cascade 系统
  （`bUpdateOnDedicatedServer`），以及录制期间按所属 Actor 类 **创建** 了多少个：引擎会丢弃它们要显示或播放的内容，但创建它们以及
  周围逻辑的开销仍然存在。多播 RPC 也会在服务器上运行。
- 按类统计的 **在服务器上生成的 Actor**；不进行复制却带有特效或声音组件的类会被标出（可能是只有客户端需要的特效）。
- 写出报告时 **服务器内存中的资源**：声音、纹理、Niagara 和 Cascade 系统的数量和大小。没有图形或音频的打包服务器不会加载它们的数据，
  所以其大小通常接近 0；在编辑器中会包含编辑器自己的资源。

每项发现都会成为建议（*值得检查*），说明要改什么以及何时保留；有追踪时，建议还会说明这类工作每个 Tick 花了多少时间。
巡查在服务器的 Actor Tick 之后每 2 秒运行一次，并测量自身开销（测试中每次约 0.05 ms）；特效组件由仅在录制期间安装的对象创建监听器计数。
JSON 摘要的 `serverWork` 中也有相同内容。

## 检查这里的时间花在哪里

性能分析器窗口中的 **检查这里的时间花在哪里**（游玩时；或在游戏控制台中使用 `gm.NetProfiler.Experiment`）会在你所站的位置
逐一关闭各项并测量：

- **GPU**，游戏暂停以保持画面不变：半分辨率、动态阴影、Lumen 全局光照和反射（启用时）、半透明、后期处理、雾、云、天空大气、
  粒子、骨骼网格体、静态网格体、地形、植被、环境光遮蔽、贴花、屏幕空间反射。
- **游戏线程**，游戏保持运行：最常见的 Tick Actor 类的 Tick（玩家控制的 Pawn、控制器和游戏框架 Actor 保持开启），
  然后是最常见的组件类的 Tick。

每个开关都在两段全部开启的时段之间测量；变化是与这两段平均值的差，两段之间的差异显示为噪声。每项结束后都会全部恢复
（总共约一分钟）。结果是报告列表中的一页。关闭某项只能说明它在这里的开销，而不能说明如何降低开销，且各项开销会相互重叠。
录制期间不能进行（会混入录制）。命令行：`-GMNetProfilerExperiment=gpu|cpu|all`
（`-GMNetProfilerExperimentAfter=<秒>`，默认 10；加上 `-GMNetProfilerQuit` 则在写出页面后退出）。

## Unreal Insights

性能分析器窗口中的 **录制 Unreal Insights 追踪** 默认开启，并包含 `net` 通道（打包版本或服务器的命令行中为 `-GMNetProfilerInsights`
或 `=<通道>`）：追踪随每次录制开始和停止，报告会读取它（见上）。`.utrace` 文件写在报告旁边，报告会给出其名称，每次卡顿和每个标记
都是其中的书签。**在 Unreal Insights 中打开** 会打开屏幕上报告的追踪。

- **录制什么**：常用通道的复选框、快速选择（轻量、常规、加载、渲染、网络）、进程的其他所有通道在 **其他通道** 下，
  以及可自由填写的列表（与 `-trace=` 一样的通道或预设）。无法录制的名称会就地列出。标为仅启动时可用的通道（内存分配）
  需要改在命令行使用 `-trace=`。
- **录制多少**：最大文件（默认 2048 MB）和最长时间。到达上限时只停止追踪，录制继续。
- **分段**：读取追踪每 MB 约需 9 MB 内存。如果开始时的可用内存不足以读取达到上限大小的追踪，追踪会分段写出
  （`trace.utrace`、`trace.part2.utrace`……），每段都小到可以读取，报告会依次读取（实测：分成 128 MB 段的 682 MB 追踪用约 1.3 GB
  内存读完；数值与同一场景单文件录制一致）。内存充足时就是一个文件。性能分析器窗口中的 **内存不足时拆分跟踪**（默认开启），
  或 `gm.NetProfiler.InsightsPartMB`（0 = 如上，-1 = 始终一个文件，N = 每段 N MB）。两段之间的瞬间（一两帧）不在追踪中；
  在 Unreal Insights 中打开会打开第一段。
- 只精确录制所选的通道；之前的状态会在之后恢复。
- 其他人已在录制的追踪（GM Client Profiler 的、编辑器的追踪按钮、命令行中的 `-trace=`）绝不会被停止或重启。录制会改为使用它：
  卡顿作为书签加入其中，本次录制需要而该追踪未录制的通道（`net`）会在录制期间打开（之后再关闭），报告从该追踪的文件中读取帧和
  按 Actor 类统计的字节。报告会给出该文件名；删除报告时不会删除它。发送到追踪服务器而非文件的追踪之后无法读取。
- 在录制继续期间写出的报告（例如持续运行的服务器上没有 `-GMNetProfilerQuit` 的 `-GMNetProfilerReportAfter`）会在录制停止时
  （`gm.NetProfiler.Stop`）读取追踪；读取需要内存和一个 CPU 核心，会体现在仍在录制的帧中。如果服务器先关闭了，在性能分析器窗口中打开该报告时读取。
- 追踪会给每帧增加一些开销。报告的运行设置会注明是否开启，避免误将开启和未开启的运行相比较；追踪开始的那一帧不计入数值。
- **复制为启动选项** 会复制在打包的 Development 版本或服务器中以相同方式录制的命令行。

## AI 助手 (MCP, UE 5.8+)

在 Unreal Engine 5.8 及以上版本中，AI 助手（Claude、Cursor、VS Code Copilot 等任何 MCP 客户端）可以通过引擎的
Model Context Protocol 服务器读取你的录制结果。用平常的话提问即可，例如“同时在线 2,000 人，每月服务器费用是多少？”
“每个玩家发送最多的复制类是哪个？”“这次修改降低了每个连接的字节数吗？”；助手会调用下面的工具，并根据你的录制结果回答。

首次设置一次：

1. 启用 **Model Context Protocol** 插件（编辑 > 插件，Experimental），然后重启编辑器。
2. 启动其服务器：项目设置 > 插件 > Model Context Protocol > **Auto Start Server**，或使用
   `-ModelContextProtocolStartServer` 启动编辑器。地址为 `http://127.0.0.1:8000/mcp`，只接受本机连接。
3. 将助手连接到该地址。Claude Code：`claude mcp add --transport http unreal http://127.0.0.1:8000/mcp`

工具位于工具集 `GMNetProfilerToolset` 中（引擎的工具搜索会在 `list_toolsets` 中列出它）：

| 工具 | 回答的内容 |
|---|---|
| ListCaptures | 录制列表，最新的在前（按角色筛选：Server、Client、Game、Editor） |
| GetCaptureSummary | 关键数值以及附带依据的推荐修复 |
| GetConnectionCosts | 每个连接每秒的字节数、发送最多的类和对象、每个连接发送最多的那一秒 |
| GetBandwidthSpikes | 超过平时两倍的秒，以及那时发送了什么 |
| GetServerTickBreakdown | 相对于 tick 间隔的 net receive、actor tick、net send；丢包、ping、饱和 |
| GetServerHiddenWork | 专用服务器上的动画、特效与声音组件以及特效 Actor |
| EstimateServerCost | 按你的人数和价格计算的每月出站流量与机器费用 |
| GetCostSavings | 每月花钱最多的项目：复制类、游戏线程作用域、无人看见的工作 |
| CompareCaptures | 逐项指标的前后对比、回退判定、对比页面 |
| GetRecordingStatus, StartRecording, StopRecording | 在此编辑器中录制（录制前助手会先询问） |

关于服务器费用估算：

- 需要在有玩家连接时于专用服务器上录制的数据。价格（每 GB 出站流量、每台机器每小时）和人数由助手询问你；插件中不包含任何价格。
- 只有一份录制时，复制时间被视为每个玩家的工作，其余 tick 时间被视为固定工作。再录制一份玩家人数明显不同的服务器录制，
  就会实际测出固定部分和每个玩家的部分。
- 容量只按服务器 CPU 计算（不考虑内存和带宽上限），录制所用电脑的 CPU 被视为服务器的 CPU，机器按全天高峰人数计算。
  每个回答都会列出这些假设和可信度。这是估算，不是报价。

说明：

- 除录制外均为只读：工具只读取 `Saved/Profiling/GMNetProfiler` 中的报告，不更改其他任何内容。
- MCP 服务器及其端口属于 Unreal 的 Model Context Protocol 插件，只有在你启用并启动它时才会运行；GM Net Profiler
  本身不打开任何端口。除非助手发送，报告不会离开你的电脑。
- 在 5.8 上本插件依赖引擎的实验性插件 **Toolset Registry**，因此编辑器会启用它（同时启用 Python Editor Script Plugin、
  Editor Scripting Utilities 和 File Sandbox）。若要保持关闭，请从 `GMNetProfiler.uplugin` 中删除
  `GMNetProfilerCoreMCP`、`GMNetProfilerMCP` 模块和 `ToolsetRegistry` 条目。
- 仅限编辑器，仅限 Windows。UE 5.4 至 5.7 版本的插件不包含此工具集。

## 语言

编辑器菜单、性能分析器窗口和通知跟随编辑器语言。包含：英语、韩语、日语、简体中文、德语和法语。无论游戏支持哪些语言，
游戏内叠加层都使用与报告相同的语言；`gm.NetProfiler.OverlayLanguage en`（或 `ko`）可以指定。每份 HTML 报告都在一个文件中
包含所有这些语言：右上角的按钮无需脚本即可切换，报告以写出者的语言打开（编辑器中为编辑器语言，游戏或服务器中为操作系统语言）。
CSV 和 JSON 文件始终为英语，因此脚本和 CI 在任何地方读取的键都相同。插件绝不会往游戏自己的语言列表中添加语言。

## 阅读报告

共同的部分（结论、帧工作耗时、卡顿、标记、通道、整个会话）与
[GM Client Profiler](../GMClientProfiler/README.zh-Hans.md#阅读报告) 相同。
在服务器上，预算是其 Tick 间隔（`NetServerMaxTickRate`，例如 30 Hz 时为 33.3 ms），结论使用帧 **工作** 时间，
所以空闲等待下一个 Tick 的服务器不会被算作慢。

**什么在占用带宽**（按 Actor、对象、属性）是 Unreal Insights 的 Networking Insights 所显示的内容：用
`-trace=default,net -NetTrace=1 -tracefile` 录制。报告会说明当时是否在录制这样的追踪并给出文件名（卡顿和标记会作为书签加入其中）。
性能分析器本身不按类拆分带宽：游戏运行时引擎无法低成本地提供这些信息，而猜测不会准确。

**运行设置** 与 GM Client Profiler 一样列出影响数值的内容。在专用服务器上是帧率限制和服务器 Tick 率；在任何地方都包括被分析世界的
网络驱动上生效的 **网络模拟**（`PktLag`、`PktLagVariance`、`PktJitter`、`PktLoss`、`PktDup`、`PktOrder`、`PktIncomingLagMin/Max`、
`PktIncomingLoss`，由 `NetEmulation.*` 命令或 `-PktLag=` 之类的选项设置）。录制期间的改动会连同时间和帧一起列出。

**网络** 部分新增：

- **流量摘要**：被分析世界的平均和峰值（1 秒内）发送和接收 KB/s，以及双向丢包，只使用游玩行（与其他数值一样，不含地图加载、预热和写报告）。
- **连接数**：每个连接，按饱和频率排序：连接时长、发送 KB/s、其 **上限**（引擎允许它的速率：服务器的 `MaxClientRate` /
  `MaxInternetClientRate` 与客户端的 `ConfiguredInternetSpeed` / `ConfiguredLanSpeed` 中较低者；如有变化则为范围）、接收 KB/s、
  **饱和**（它用完带宽额度、导致引擎推迟向它复制的 Tick 所占比例）、加入后头 3 秒的饱和单独显示（初始复制通常会短暂触及上限）、
  被推迟的复制、往返时间平均 / 最大、丢包。
  连接命名为 `Client 1`、`Client 2`……（在客户端上为 `Server`），因此分享报告时不会带上玩家地址；`gm.NetProfiler.ShowAddresses 1`
  则改用 `ip:port` 命名。
  饱和的连接意味着游戏要发送的超过速率上限所允许的：少发一些（相关性、更新频率、休眠、更小的属性），或者提高上限。
- **不同连接数的开销**：每种连接玩家数下的 World Tick 和网络发送，以及每增加一个连接的估算开销（穿过典型值的直线），用来查看服务器如何扩展。

## 通道

| 通道 | 含义 | 引擎数据源 |
| --- | --- | --- |
| World tick | 联网世界中 `UWorld::Tick` 的全部 | `OnWorldTickStart` -> `OnWorldTickEnd` |
| Net receive | 传入的数据包和 RPC（`UNetDriver::TickDispatch`） | `OnWorldTickStart` -> `OnPostTickDispatch` |
| Actor tick | 所有 Tick 组：Actor、组件、物理 | `OnWorldPreActorTick` -> `OnWorldPostActorTick` |
| Net send | 复制和发送（`UNetDriver::TickFlush`） | `OnPreTickFlush` -> `OnPostTickFlush` |
| Sent / Received | 每帧字节数，包含引擎对每个数据包 28 字节 IP/UDP 头的估算 | `UNetDriver::OutTotalBytes` / `InTotalBytes` |
| Packets sent / received | 每帧数据包数 | `UNetDriver::OutTotalPackets` / `InTotalPackets` |
| Sent / Received packets lost | 对方报告的丢包 / 检测到的序号缺口 | `UNetDriver::OutTotalPacketsLost` / `InTotalPacketsLost` |
| Connections, Saturated connections | 打开的连接；本帧触及带宽额度的连接 | `ClientConnections`、`UNetConnection` 饱和分析 |
| Round trip (avg / worst connection) | 引擎对每个连接往返时间的估算 | `UNetConnection::AvgLag` |
| Frame, Frame (work), Idle | 与 GM Client Profiler 相同；在服务器上 Idle 是等待下一个 Tick 的时间 | `FApp` |
| Memory (physical / committed), System memory free | 进程工作集和已提交内存、可用物理内存；会报告会话中的稳定增长（内存泄漏检查，CI 中为 `-GMNetProfilerMaxMemoryGrowth=`） | 引擎每帧的内存快照 |

## 控制台、变量和命令行

与 GM Client Profiler 相同的一套，控制台前缀为 `gm.NetProfiler.`，参数前缀为 `-GMNetProfiler`：

| | |
| --- | --- |
| 命令 | `Start`、`Stop`、`Report [frames]`、`ExportHtml [path]`、`ExportCsv [path]`、`Marker <text>`、`OpenWindow`、`Experiment [gpu\|cpu\|all]`、`ExperimentCancel` |
| 变量 | `TargetFPS`（服务器默认：其 Tick 率）、`HitchMultiplier`（2）、`WarmupSeconds`（0）、`BufferFrames`（18000）、`Overlay`、`MenuKey`（Ctrl+F11）、`RecordKey`（Ctrl+Shift+F11）、`CornerButton`（-1）、`OverlayKey`、`OverlayReportKey`（无按键）、`OverlayScale`、`OverlayLanguage`（与报告相同）、`CaptureName`（空）、`Insights`（1）、`InsightsChannels`、`InsightsExtra`、`InsightsMaxMB`（2048）、`InsightsMaxSeconds`（0）、`InsightsNamedEvents`（0）、`InsightsPartMB`（0）、`RecordPIE`、`AutoReportOnExit`（1）、`ShowAddresses`（0）、`Baseline`（报告路径）、`MaxRegression`（10） |
| 参数 | `-GMNetProfiler`、`-GMNetProfilerName=<text>`、`-GMNetProfilerReportAfter=<s>`、`-GMNetProfilerQuit`、`-GMNetProfilerCI`、`-GMNetProfilerMaxOverBudget=<%>`、`-GMNetProfilerMaxHitches=<n>`、`-GMNetProfilerWarmup=<s>`、`-GMNetProfilerInsights[=<channels>\|0]`、`-GMNetProfilerOverlay=<1|2>`、`-GMNetProfilerBaseline=<report>`、`-GMNetProfilerMaxRegression=<%>`、`-GMNetProfilerMaxMemoryGrowth=<MB/min>`、`-GMNetProfilerExperiment=<gpu\|cpu\|all>` |

CI 示例（退出码 0 = 通过，1 = 失败，2 = 无法写出报告；JSON 摘要中包含网络数值）：

```
UnrealEditor.exe MyGame.uproject /Game/Maps/Arena -server -GMNetProfilerReportAfter=600 ^
  -GMNetProfilerQuit -GMNetProfilerCI -GMNetProfilerWarmup=30 -GMNetProfilerMaxOverBudget=1
```

与基线报告比较（服务器 Tick 工作、P99、1% low、每分钟卡顿；性能退化会使 CI 失败）的方式见
[GM Client Profiler](../GMClientProfiler/README.zh-Hans.md#与基线比较)。

## 精度

在一台机器上用多个客户端、每个进程都运行性能分析器进行了核对：带有复制移动 Actor 的压力场景上的专用服务器（5.8）、Lyra 实际游玩中的
打包专用服务器（5.8）、从编辑器用 `-server` 运行的专用服务器（5.6 和 5.8，Lyra），以及 Lyra 实际游玩中的打包监听服务器（5.6，启动器引擎）：

- 服务器报告发送的字节和数据包等于客户端报告接收的，反之亦然，差异仅在比较窗口边缘的帧内（通常低于 0.5%）。把一个客户端限制为
  4000 B/s 时，正是那个连接被报告为饱和并受限。
- 从编辑器用 `-server` 运行的服务器测得的是打包服务器的流量，而不是其 CPU 开销：在 Lyra 中（5.8，两个受控客户端，同一地图），
  每秒字节和数据包与打包专用服务器相差 4% 以内，而 World Tick 和帧工作耗时约为 1.5 倍（编辑器版本、未烘焙内容；World Tick 中位数
  5.5 ms 对 3.6 ms）。它适合用来看带宽、复制，以及同一环境下的前后比较；Tick 预算请在打包服务器上判断。打包的监听服务器还会渲染主机的游戏，
  所以它的帧就是游戏帧。
- Linux 打包专用服务器（5.8，WSL 2 中的 Ubuntu 26.04，Windows 客户端）：一个客户端空闲时，双向字节和数据包相等；在三个客户端的压力场景中，
  61 秒内相差 0.03% 以内，无丢包。它的追踪在 Windows 编辑器中打开，并补全了原因和按 Actor 的流量。录制期间用 SIGTERM 或 Ctrl+C 停止时，
  以退出码 0 结束，并写出到那时为止录制内容的报告。
- 在打包专用服务器上（5.8，Linux 和 Windows，一个客户端，追踪在 Windows 编辑器中读取）故意制造的已知问题：25 ms 的 Actor Tick 以每个
  Tick 25.0 ms 被第一个点名；模拟的丢包按引擎统计的数值报告；复制数组每帧变化的类在按类流量中排在第一；服务器上没人看到的工作以已知数量
  （播放动画的网格体、特效 Actor、声音组件）被找到。
- 网络接收 + Actor Tick + 网络发送绝不超过 World Tick，World Tick 绝不超过帧工作耗时。
- 接收方停顿几秒（其套接字缓冲区溢出）时，引擎报告丢失的数据包会出现在丢包通道中：丢包会被报告，不会被隐藏。
- 复制对象：在 150 个移动 Actor 旁放三个复制数组每帧变化的始终相关 Actor，每个连接的明细都会把该类排在第一（在每个连接上占对象数据的三分之二）；
  每个连接的字节数在其 UDP/IP 头估算范围内与引擎一致。

## 限制

- UE 5.8 引擎问题：录制了 Unreal Insights `cpu` 通道的打包 Development 或 Test 游戏、客户端或服务器在关闭时，即使已正常关闭并写出所有文件，
  退出码也是 777003 而不是 0（在全局析构阶段引擎对线程追踪缓冲区的检查；引擎自己的 `-trace=cpu` 也一样；在 5.8.4 上确认，5.6.1 未确认）。
  当本性能分析器打开了该通道时，进程会在引擎关闭后以自己的退出码结束：0，或在 CI 模式下使用 `-GMNetProfilerQuit` 时为 1 / 2。
  由其他人开始的追踪（`-trace=cpu`）仍以 777003 结束；本性能分析器不会更改它未追踪的进程（包括 commandlet）的退出。
- 复制数据按对象和类拆分（来自追踪的网络部分），不按属性拆分；同一追踪中，Unreal Insights 的 Networking Insights 会显示属性。
  复制单个 Actor 的 CPU 开销没有从网络驱动的作用域中分离出来。
- 追踪在 `InsightsMaxMB`（2048 MB）时停止：长会话后面的部分不会被拆分统计。
- 读取追踪需要约其大小 8 到 9 倍的可用内存；开始时可用内存较少时追踪会分段写出（见 Unreal Insights），若届时连一段都无法读取，
  就不读取，报告会说明（在性能分析器窗口中再次打开会重试）。
- 读取追踪期间，引擎的 `LogTraceServices` 日志会被静音（UE 5.6 会把几微秒顺序错乱的 GPU 时间戳记录为错误并自行修正；遇到日志错误就失败的
  流水线会在每次录制时失败）。之后会恢复到启动时的级别。
- 字节数是引擎统计的数值，包含其 IP/UDP 头估算，而不是抓包结果。
