# GM Net Profiler

**English** · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-Hans.md) · [Deutsch](README.de.md) · [Français](README.fr.md)

Server tick cost and network traffic for Unreal Engine multiplayer games: world tick split into net receive, actor tick
and net send, bytes and packets per frame, packet loss, round trip, and which connections ran out of bandwidth.
Recorded every frame on the server (or client) and written as an HTML report. No setup, no account, no extra ports.

![A listen server with two clients, the overlay on the server's window](../images/en/net-overlay.png)
<sub>Scene: Lyra Starter Game, an Epic Games sample project (not included).</sub>

Every number is read from the engine's own counters (`UNetDriver`, `UNetConnection`, world tick delegates) and was
checked by comparing what one side sent with what the other side received (see [Accuracy](#accuracy)).

- Engines: Unreal Engine 5.4 to 5.8, Windows (Win64) servers and clients. Checked on 5.6.1 and 5.8.4 (below), and on
  5.4, 5.5 and 5.7 with a server and a client run from the editor. Generic replication; no dependency on a specific
  networking system.
  - Packaged dedicated server (`<Game>Server.exe`): tested on 5.8.4.
  - Linux: only a packaged **dedicated server** on **5.8.4** was tested (Ubuntu 26.04 under WSL 2, Windows clients). Linux
    game clients and Linux servers on other engine versions were not tested. A packaged server does not read its own
    trace; copy the report folder to Windows and open the report in the editor (the report says so).
  - On 5.6.1: dedicated server run from the editor binaries (`UnrealEditor <Project>.uproject <Map> -server`) and packaged
    listen server. A packaged dedicated server is not built there: that needs an engine built from source (see below).
- Development tool only: excluded from Shipping builds. It opens no ports and sends nothing anywhere; a dedicated server
  records locally and writes its report to disk.
- Works alongside GM Client Profiler (different console prefix, hotkeys and overlay corner).
- UE 5.8+: AI assistants (Claude, Cursor, any MCP client) can read your recordings and estimate your monthly server cost: see [AI assistants (MCP, UE 5.8+)](#ai-assistants-mcp-ue-58).

## Your first report in five minutes

### In the editor (listen server or client, Play In Editor)

1. Install it from Fab, open your project, enable **GM Net Profiler** in **Edit > Plugins** and restart the editor
   (or copy the `GMNetProfiler` folder into your project's `Plugins` folder). A **Net** button appears next to **Play**.
2. Click **Net** (or **Tools > GM Net Profiler > Open Profiler Window**).

   ![The profiler window](../images/en/net-window.png)

3. Set the Play options to a networked mode (for example **Play As Listen Server** with 2 or more players), click
   **Start Profiling**, then **Play**. In single-process PIE it follows the server world only; its overlay (top right) is
   on the server's window.
4. Stop playing and click **Stop and Write Report**. The report appears in the window: whether the server's tick fits its
   budget, what each player adds, how much is sent per player, and what to do first.

   ![The report in the profiler window](../images/en/net-report.png)
   <sub>Scene: Lyra Starter Game (not included). Measured in the editor; use a packaged Development build for final numbers.</sub>

### On a dedicated server

Add `-GMNetProfilerReportAfter=300 -GMNetProfilerQuit` to the server command line. It records five minutes, writes the
report to `<Project>/Saved/Profiling/GMNetProfiler/Captures/<time>_..._<process>/` (one folder per recording, with its trace) and exits. Leave out `-Quit` to keep the server running;
`-GMNetProfiler` alone records until you write a report. Open the report in the profiler window in the editor (it lists
the reports of servers run from the same project with `-server`, of builds in `Saved/StagedBuilds`, and of folders added
with **Add a Packaged Build...**).

A packaged dedicated server is a Server target, which Unreal Engine only builds with an engine built from source (the
Epic Games Launcher engine cannot): copy the `GMNetProfiler` folder into your project's `Plugins` folder and package
the server with that engine. Without one, run the server from the editor binaries with `-server` (same flags): its traffic
figures match a packaged server's, its CPU times are higher (see [Accuracy](#accuracy)).

### Other ways

**Record Every Play Session** in the profiler window, **Ctrl+Shift+F11** while playing to start recording or to stop and save,
**Ctrl+F11** for the menu in the game, and `gm.NetProfiler.Start` / `gm.NetProfiler.Stop` in the console.
If a server shuts down normally with frames not yet reported, the report is written first.
Name captures with `-GMNetProfilerName=<text>` or `gm.NetProfiler.CaptureName`. The profiler window (list with map, length
and hitches, notes, Record Again, comparing two reports, a zip to share, delete) works as in
[GM Client Profiler](../GMClientProfiler/README.md#the-profiler-window).

![The network part of a report](../images/en/net-report-network.png)
<sub>Scene: Lyra Starter Game (not included).</sub>

## In a packaged game

Works in every configuration except Shipping (Debug, DebugGame, Development, Test). Nothing has to be set up:

- A **small button in a corner** of the game says that this build can be measured, whether it is recording, and which key
  opens the menu. It is not shown in Play In Editor and in runs with `-unattended`. A dedicated server has
  no screen: use its command line (step 2 above).
- **Ctrl+F11** opens the **menu** (or click the corner button when the game shows the mouse): start and stop recording, save a report,
  add a marker, figures on the screen, target frame rate, Unreal Insights, open the newest report or its folder.
  Click, or press the number in front of a line; Esc closes it. The game goes on running; while the menu is open the mouse
  belongs to it, afterwards to the game as before.
- **Ctrl+Shift+F11** starts recording, and stops it and saves the report, without the menu.
- **Start recording whenever this game starts** in the menu: from then on starting the game is enough. Closing it normally
  saves the report. What the menu sets is kept in `Options.ini`, in the folder that holds `Captures/`.
- On the command line: `-GMNetProfiler` records from the start, `-GMNetProfilerReportAfter=60 -GMNetProfilerQuit` records 60 s and exits,
  `-GMNetProfilerMenu` opens the menu, `-GMNetProfilerCornerButton=0` hides the button (`=1` shows it everywhere).

Reports are in the packaged game's own folder: `<package>/<Game>/Saved/Profiling/GMNetProfiler/`. The profiler window in the editor
lists those of builds in the project's `Saved/StagedBuilds`; for any other place use **Add a Packaged Build...** there.

## At a glance

The top of every report answers three questions before any table: **is it fine, where does it go wrong, and what to do
first**. On a dedicated server it speaks of ticks and the tick budget, not frames and fps.

- **State in one word and one sentence**: *Room to spare*, *Over at times* or *Over budget*, with the typical tick work
  against the tick budget as a bar ("Typical tick work 4.4 ms of the 33.3 ms tick budget (30 Hz): 13%").
- **The path**: the questions an experienced developer asks, with the answer this capture gave marked and the answers it
  did not give shown small: *Do ticks fit the budget?* &rarr; *How much room is left?* or *How do ticks go over?* &rarr;
  *What to do first?* (a link to that advice).
- **The figures that matter most**: typical tick work, the slowest 1% of ticks, the share over budget, hitches, and from
  the server's own data **what each player adds** to the world tick (with an estimate of how many players fit the budget:
  a straight line from the most players measured, shown only from 2 measured players and only up to 4x what was measured),
  **sent per player**, and **work nobody sees** (below). Every other summary figure is one click away.

![At a glance](../images/en/net-report-glance.png)
<sub>Scene: Lyra Starter Game (not included).</sub>

## What to improve first

Every report starts with advice that follows from its own figures, the most important first. Each entry names the figures
it rests on and says whether they were **measured** or are only **worth checking**; where the figures allow it, it also says
what an improvement can bring at best (for example which unit is the next limit). When nothing is wrong it says so, with the
time to spare. Notes below it say what could make the figures misleading (measured in the editor, a short capture, settings
changed during it). The advice cannot see your code: change one thing, record the same route again and compare with the
baseline. The JSON summary has the same under `recommendations` (stable ids).

## What took the time (from the trace)

Every capture records an Unreal Insights trace by default, and right after the report is written the trace is read in the
background (seconds for a few minutes of play). The report is then written again with a **What took the time** section, a
line under the matching advice ("most time of their own on the game thread: `BP_Enemy_C` 3.2 ms ...") and, under every
row of the Hitches table, the chain of scopes that held that hitch's extra time:

- **Hitches: what held the extra time**: for each hitch during play, the thread (game, render, task threads or GPU) with
  the most extra work against a typical frame, then the innermost scope holding most of it. Grouped, so "22 of 22 hitches:
  `UWorld_Tick` &rsaquo; `ConditionalCollectGarbage`" stands out.
- **Where a frame's time goes**: game thread, render thread, task threads and GPU passes as trees of the biggest scopes, per
  frame on average, with the largest time of their own. GPU pass times count only the GPU's busy time (they add up to the
  report's GPU figure); async compute is shown beside the graphics queue.
- **By kind of work**: under each of the game thread and the task threads, their own time split into garbage collection
  and loading, animation, physics, movement, networking, AI and navigation, effects and sound, UI, Blueprint script and
  other, with the largest scopes of each. A rough split by scope name (`ABP_...`, `CharacterMovement`, `NetDriver`,
  `Niagara`...): a scope named after an actor or a component class counts as other, whatever it does.
- **The slowest GPU frames**: what grew in the slowest 5% of GPU frames against typical ones.
- **Replicated objects per connection** (network part of the trace): for every connection, which classes and which single
  objects filled the sent data (an actor counts with its components and subobjects), and what filled the busiest second.
  The trace counts packet contents; the engine's byte counts in the Network section also include each packet's UDP/IP header.

Names are the engine's own scope names: functions, render passes, and actor and component ticks by object name without its
number (`BP_Enemy_C` for `BP_Enemy_C_3`). In the editor the report updates by itself; a packaged game cannot read traces,
so its report says so and the trace is read when that report is opened in the editor's profiler window (with its `.utrace`
next to it). Turn the trace off (`gm.NetProfiler.Insights 0`, `-GMNetProfilerInsights=0`, or the check box) when only the frame figures matter: it adds a few
percent of work to every frame and writes a few MB per second. The JSON summary has the same under `causes`.

## Server work nobody sees

A dedicated server has no screen and no sound. The engine already skips there what is started through the usual
functions: sounds (`UGameplayStatics`), Niagara and Cascade systems spawned through their libraries, Niagara activation,
Cascade updates, cloth, widget components and skeletal mesh physics (each unless a setting turns it back on). What still
runs, and what the **Server work nobody sees** section (dedicated server worlds only) shows:

- **Animation**: skeletal meshes whose animation the server ticked, counted exactly right after the actor tick
  (`PoseTickedThisFrame`), by actor class and component, with their `Visibility Based Anim Tick Option`:
  `AlwaysTickPoseAndRefreshBones` animates and computes every bone each tick, `AlwaysTickPose` (the default of every
  `ACharacter`) animates each tick, `OnlyTickMontages...` only while a montage plays, `OnlyTickPoseWhenRendered` never on
  a server. Measured in Lyra 5.8 (packaged dedicated server, L_Expanse): animation took about 1.2 ms of the server's game
  thread per tick, about 28% of its work. Keep it where the server needs the pose (hit checks against bones,
  gameplay sockets, root motion from the animation graph, notifies that drive gameplay).
- **Effect and sound components** (Niagara, Cascade, audio, decals, widgets) in the server world: how many existed and
  ticked, Cascade systems updated on the server (`bUpdateOnDedicatedServer`), and how many were **created** while
  recording, by owning actor class: the engine discards what they would show or play, but creating them and the logic
  around them still cost. A multicast RPC also runs on the server.
- **Actors spawned on the server**, by class; a class that does not replicate but carries effect or sound components is
  marked (probably an effect only clients need).
- **Assets in the server's memory** when the report is written: sounds, textures, Niagara and Cascade systems, count and
  size. A packaged server without graphics or audio does not load their data, so their size is usually near 0; in the
  editor the editor's own assets are included.

Each finding becomes advice (*worth checking*) with what to change and when to keep it; with a trace, the advice also says
how much time that kind of work took per tick. The look-around runs every 2 s right after the server's actor tick and
measures itself (about 0.05 ms per look in the tests); effect components are counted by an object-creation listener that
is installed only while a capture runs. The JSON summary has the same under `serverWork`.

## Checking what costs the time here

**Check What Costs the Time Here** in the profiler window (while playing; or `gm.NetProfiler.Experiment` in a game's console)
measures by switching things off, one at a time, where you stand:

- **GPU**, with the game paused so the picture stays the same: half resolution, dynamic shadows, Lumen global illumination
  and reflections (when in use), translucency, post-processing, fog, clouds, sky atmosphere, particles, skeletal meshes,
  static meshes, landscape, foliage, ambient occlusion, decals, screen space reflections.
- **Game thread**, with the game running: the ticks of the most common ticking actor classes (player-controlled pawns,
  controllers and game framework actors stay on), then of the most common component classes.

Each switch is measured between two periods with everything on; the change is the difference from their average, and how
much those two differed is shown as the noise. Everything is put back after each one (about a minute in all). The result is
a page in the report list. Switching off shows what something costs here, not how to make it cheaper, and costs overlap.
Not while recording (it would mix into the recording). From the command line: `-GMNetProfilerExperiment=gpu|cpu|all`
(`-GMNetProfilerExperimentAfter=<s>`, default 10, and `-GMNetProfilerQuit` to exit when the page is written).

## Unreal Insights

**Record an Unreal Insights trace** in the profiler window is on by default, with the `net` channel (`-GMNetProfilerInsights`,
or `=<channels>`, on the command line of a packaged build or server): a trace starts and stops with every capture, and the
report reads it (above). The `.utrace` file is written next to the report, the report names it, and every hitch and marker is
a bookmark in it. **Open in Unreal Insights** opens the trace of the report on screen.

- **What**: check boxes for the common channels, quick choices (Light, Normal, Loading, Rendering, Network), every other
  channel of the process under **Other channels**, and a free list of your own (channels or presets, as for `-trace=`).
  Names that cannot be recorded are listed right there. Channels marked as start-up only (memory allocations) need
  `-trace=` on the command line instead.
- **How much**: largest file (default 2048 MB) and longest time. At the limit only the trace stops; the capture goes on.
- **Parts**: reading a trace takes about 9 MB of memory per MB of trace. When the free memory at the start could not read a
  trace as large as the limit, the trace is written in parts (`trace.utrace`, `trace.part2.utrace`, ...), each small
  enough to be read, and the report reads them one after another (measured: a 682 MB trace in 128 MB parts was read with
  about 1.3 GB of memory; its figures match a one-file capture of the same scene). With enough memory it stays one file. **Split the trace when memory
  is short** in the profiler window (on by default), or `gm.NetProfiler.InsightsPartMB` (0 = so, -1 = always one file, N = parts of
  N MB). The moment between two parts (a frame or two) is not in the trace; Open in Unreal Insights opens the first part.
- Exactly the chosen channels are recorded; the state they had before is put back afterwards.
- A trace somebody else is already recording (GM Client Profiler's, the editor's trace button, `-trace=` on the command line)
  is never stopped or restarted. The capture uses it instead: hitches are bookmarked in it, the channels this capture needs
  that it does not record (`net`) are switched on for the capture (off again afterwards), and the report reads its frames and
  bytes per actor class from that trace's file (or files). The report names that file; it is not deleted with the report.
  A trace sent to a trace server instead of a file cannot be read afterwards.
- A report written while the capture goes on (`-GMNetProfilerReportAfter` without `-GMNetProfilerQuit`, as on a server left
  running) reads its trace when the capture stops (`gm.NetProfiler.Stop`); reading takes memory and a CPU core, which would
  show in the frames still being recorded. If the server is closed first, opening the report in the profiler window reads it.
- Tracing adds some cost to every frame. The run settings of the report say whether it was on, so runs with and without
  it are not compared by accident; the frame in which the trace started is kept out of the figures.
- **Copy as launch options** copies the command line that records the same way in a packaged development build or server.

## AI assistants (MCP, UE 5.8+)

On Unreal Engine 5.8 and later the plugin also gives AI assistants (Claude, Cursor, VS Code Copilot or any MCP client)
read access to your recordings through the engine's Model Context Protocol server. Ask in plain words, for example
"What will 2,000 players cost me per month?", "Which replicated class sends the most to each player?" or "Did my
change lower the bytes per connection?"; the assistant calls the tools below and answers from your captures.

Set up once:

1. Enable **Model Context Protocol** (Edit > Plugins, Experimental) and restart the editor.
2. Start its server: Project Settings > Plugins > Model Context Protocol > **Auto Start Server**, or start the editor
   with `-ModelContextProtocolStartServer`. It listens on `http://127.0.0.1:8000/mcp` (local connections only).
3. Connect your assistant to that address. Claude Code: `claude mcp add --transport http unreal http://127.0.0.1:8000/mcp`.

The tools are in the toolset `GMNetProfilerToolset` (the engine's tool search lists it under `list_toolsets`):

| Tool | Answers |
|---|---|
| ListCaptures | Recordings, newest first (filter by role: Server, Client, Game, Editor) |
| GetCaptureSummary | Key numbers and the recommended fixes with their evidence |
| GetConnectionCosts | Bytes per second per connection, top replicated classes and objects, each connection's peak second |
| GetBandwidthSpikes | Seconds over twice the typical traffic, and what sent it |
| GetServerTickBreakdown | Net receive, actor tick, net send against the tick interval; loss, ping, saturation |
| GetServerHiddenWork | Animation, effect and sound components and effect actors on a dedicated server |
| EstimateServerCost | Monthly egress and machine cost for your player counts and prices |
| GetCostSavings | What costs the most money per month, by replicated class, game thread scope and hidden work |
| CompareCaptures | Before/after per metric, regression verdict, comparison page |
| GetRecordingStatus, StartRecording, StopRecording | Record in this editor (the assistant asks before recording) |

About the server cost estimate:

- It needs a capture recorded on the dedicated server with players connected; the assistant asks you for your prices
  (egress per GB, machine per hour) and player counts: the plugin contains no prices.
- With one capture, replication time is taken as the per-player work and the rest of the tick as fixed. Record a second
  server capture with a clearly different player count and the fixed and per-player parts are measured instead.
- Capacity is limited by server CPU only (memory and bandwidth limits are not applied), the recording machine's CPU is
  taken as the server's, and machines are counted for peak players all day. Every answer lists these assumptions and a
  confidence. It is an estimate, not a quote.

Notes:

- Read-only except recording: the tools read the reports in `Saved/Profiling/GMNetProfiler`; they change nothing else.
- The MCP server and its port belong to Unreal's Model Context Protocol plugin and run only when you enable and start
  it; GM Net Profiler opens no port of its own. Reports never leave your machine unless your assistant sends them.
- On 5.8 the plugin depends on the engine's experimental **Toolset Registry** plugin, which the editor then enables (with
  Python Editor Script Plugin, Editor Scripting Utilities and File Sandbox). To leave them off, remove the
  `GMNetProfilerCoreMCP` and `GMNetProfilerMCP` modules and the `ToolsetRegistry` entry from `GMNetProfiler.uplugin`.
- Editor only, Windows only. UE 5.4 to 5.7 versions of the plugin do not contain the toolset.

## Languages

The editor menus, the profiler window and notifications follow the editor's language. Included: English, Korean,
Japanese, Simplified Chinese, German and French. The in-game overlay uses the same language as reports, whatever languages your game has;
`gm.NetProfiler.OverlayLanguage en` (or `ko`) picks one. Every HTML report holds all of these languages in one file: the buttons at the top
right switch between them without any script, and the report opens in the language of whoever wrote it (the editor's
language in the editor, the operating system's language in a game or server). CSV and JSON files are always English,
so scripts and CI read the same keys everywhere. The plugin never adds a language to your game's own language list.

## Reading the report

The common sections (verdict, Frame work, Hitches, Markers, Channels, Whole session) work as in
[GM Client Profiler](../GMClientProfiler/README.md#reading-the-report).
On a server the budget is its tick interval (`NetServerMaxTickRate`, e.g. 33.3 ms at 30 Hz) and the verdict uses
frame **work** time, so a server idling until its next tick is not counted as slow.

**What uses the bandwidth** (per actor, object, property) is what Unreal Insights' Networking Insights shows: record
with `-trace=default,net -NetTrace=1 -tracefile`. The report says whether such a trace was recording and names the
file (hitches and markers are bookmarked in it). The profiler itself does not break bandwidth down by class: the
engine does not expose that cheaply while the game runs, and a guess would not be accurate.

**Run settings** list what shapes the numbers, as in GM Client Profiler. On a dedicated server that is the frame-rate
limit and the server tick rate; everywhere, the **network emulation** in effect on the profiled world's net driver
(`PktLag`, `PktLagVariance`, `PktJitter`, `PktLoss`, `PktDup`, `PktOrder`, `PktIncomingLagMin/Max`, `PktIncomingLoss`,
as set by `NetEmulation.*` commands or `-PktLag=` style options). A change during the capture is listed with its
time and frame.

The **Network** section adds:

- **Traffic summary**: average and peak (over 1 s) sent and received KB/s for the profiled world, and packet loss in
  both directions, over play rows (map loads, warm-up and report writes left out, as in the other figures).
- **Connections**: per connection, sorted by how often it was saturated: time connected, sent KB/s, its **limit** (the rate
  the engine allows it: the lower of the server's `MaxClientRate` / `MaxInternetClientRate` and the client's
  `ConfiguredInternetSpeed` / `ConfiguredLanSpeed`; a range if it changed), received KB/s,
  **Saturated** (share of its ticks in which it had used up its bandwidth allowance, so the engine held back
  replication to it), saturation in the first 3 s after joining shown separately (initial replication normally
  hits the limit for a moment), held-back replications, round trip avg / max, loss.
  Connections are named `Client 1`, `Client 2`, ... (`Server` on a client) so reports can be shared without player
  addresses; `gm.NetProfiler.ShowAddresses 1` names them by `ip:port` instead.
  A saturated connection means the game sends more than the rate limit allows: send less (relevancy, update
  frequency, dormancy, smaller properties) or raise the limits.
- **Cost by connection count**: world tick and net send at each number of connected players, and the estimated cost
  of each additional connection (a straight line through the typical values), to see how the server scales.

## Channels

| Channel | What it is | Engine source |
| --- | --- | --- |
| World tick | Everything in `UWorld::Tick` of the networked world | `OnWorldTickStart` -> `OnWorldTickEnd` |
| Net receive | Incoming packets and RPCs (`UNetDriver::TickDispatch`) | `OnWorldTickStart` -> `OnPostTickDispatch` |
| Actor tick | All tick groups: actors, components, physics | `OnWorldPreActorTick` -> `OnWorldPostActorTick` |
| Net send | Replication and sending (`UNetDriver::TickFlush`) | `OnPreTickFlush` -> `OnPostTickFlush` |
| Sent / Received | Bytes per frame, including the engine's 28-byte IP/UDP header estimate per packet | `UNetDriver::OutTotalBytes` / `InTotalBytes` |
| Packets sent / received | Packets per frame | `UNetDriver::OutTotalPackets` / `InTotalPackets` |
| Sent / Received packets lost | Loss the other side reported / sequence gaps detected | `UNetDriver::OutTotalPacketsLost` / `InTotalPacketsLost` |
| Connections, Saturated connections | Open connections; those that hit their bandwidth allowance this frame | `ClientConnections`, `UNetConnection` saturation analytics |
| Round trip (avg / worst connection) | Engine's per-connection round-trip estimate | `UNetConnection::AvgLag` |
| Frame, Frame (work), Idle | As in GM Client Profiler; on a server Idle is the wait for the next tick | `FApp` |
| Memory (physical / committed), System memory free | Process working set and committed memory, free physical memory; steady growth over the session is reported (memory leak check, `-GMNetProfilerMaxMemoryGrowth=` in CI) | The engine's per-frame memory snapshot |

## Console, variables and command line

Same set as GM Client Profiler with the `gm.NetProfiler.` console prefix and `-GMNetProfiler` flag prefix:

| | |
| --- | --- |
| Commands | `Start`, `Stop`, `Report [frames]`, `ExportHtml [path]`, `ExportCsv [path]`, `Marker <text>`, `OpenWindow`, `Experiment [gpu\|cpu\|all]`, `ExperimentCancel` |
| Variables | `TargetFPS` (server default: its tick rate), `HitchMultiplier` (2), `WarmupSeconds` (0), `BufferFrames` (18000), `Overlay`, `MenuKey` (Ctrl+F11), `RecordKey` (Ctrl+Shift+F11), `CornerButton` (-1), `OverlayKey`, `OverlayReportKey` (no key), `OverlayScale`, `OverlayLanguage` (same as reports), `CaptureName` (empty), `Insights` (1), `InsightsChannels`, `InsightsExtra`, `InsightsMaxMB` (2048), `InsightsMaxSeconds` (0), `InsightsNamedEvents` (0), `InsightsPartMB` (0), `RecordPIE`, `AutoReportOnExit` (1), `ShowAddresses` (0), `Baseline` (report path), `MaxRegression` (10) |
| Flags | `-GMNetProfiler`, `-GMNetProfilerName=<text>`, `-GMNetProfilerReportAfter=<s>`, `-GMNetProfilerQuit`, `-GMNetProfilerCI`, `-GMNetProfilerMaxOverBudget=<%>`, `-GMNetProfilerMaxHitches=<n>`, `-GMNetProfilerWarmup=<s>`, `-GMNetProfilerInsights[=<channels>\|0]`, `-GMNetProfilerOverlay=<1|2>`, `-GMNetProfilerBaseline=<report>`, `-GMNetProfilerMaxRegression=<%>`, `-GMNetProfilerMaxMemoryGrowth=<MB/min>`, `-GMNetProfilerExperiment=<gpu\|cpu\|all>` |

CI example (exit code 0 = pass, 1 = fail, 2 = a report could not be written; the JSON summary includes the network figures):

```
UnrealEditor.exe MyGame.uproject /Game/Maps/Arena -server -GMNetProfilerReportAfter=600 ^
  -GMNetProfilerQuit -GMNetProfilerCI -GMNetProfilerWarmup=30 -GMNetProfilerMaxOverBudget=1
```

Comparing with a baseline report (server tick work, P99, 1% low, hitches per minute; a regression fails CI) works as
described in [GM Client Profiler](../GMClientProfiler/README.md#comparing-with-a-baseline).

## Accuracy

Checked with several clients on one machine, each process running the profiler: a dedicated server on a stress scene
with replicated movers (5.8), a packaged dedicated server in real play in Lyra (5.8), a dedicated server run from the
editor with `-server` (5.6 and 5.8, Lyra) and a packaged listen server in real play in Lyra (5.6, launcher engine):

- Bytes and packets the server reports sending equal what the clients report receiving, and the reverse, within the
  frames at the edges of the compared window (typically under 0.5%). With one client limited to 4000 B/s, exactly that
  connection is reported saturated and capped.
- A server run from the editor with `-server` measures the traffic of a packaged server, not its CPU cost: in Lyra (5.8,
  two driven clients, same map) its bytes and packets per second were within 4% of a packaged dedicated server's, while
  its world tick and frame work took about 1.5 times as long (editor build, uncooked content; world tick median 5.5 ms
  against 3.6 ms). Use it for bandwidth, replication and before/after comparisons in the same setup; judge the tick
  budget on a packaged server. A packaged listen server also renders the host's game, so its frame is a game frame.
- Linux packaged dedicated server (5.8, Ubuntu 26.04 under WSL 2, Windows clients): idle with one client, bytes and
  packets in both directions were equal; on the stress scene with three clients they matched within 0.03% over 61 s,
  with no loss. Its trace opened in the Windows editor and filled in the causes and per-actor traffic. Stopped with
  SIGTERM or Ctrl+C while recording, it exits with code 0 and writes the report of what it recorded so far.
- Known problems made on purpose on packaged dedicated servers (5.8, Linux and Windows, one client, trace read in the
  Windows editor): an actor tick of 25 ms is named first with 25.0 ms per tick; emulated packet loss is reported as the
  engine counted it; a class whose replicated array changes every frame is named first in the traffic per class; work
  nobody sees on a server is found with its known counts (animated meshes, effect actors, sound components).
- Net receive + actor tick + net send never exceed the world tick, and the world tick never exceeds the frame work time.
- When a receiver stalls for seconds (its socket buffer overflows), the packets the engine reports lost appear in the
  loss channels: loss is reported, not hidden.
- Replicated objects: with three always-relevant actors whose replicated array changes every frame next to 150 moving
  actors, the per-connection breakdown names that class first (two thirds of the object data on every connection); the
  bytes per connection equal the engine's within its UDP/IP header estimate.

## Limits

- UE 5.8 engine issue: a packaged Development or Test game, client or server that recorded the Unreal Insights `cpu` channel
  ends with exit code 777003 instead of 0 when it is closed, after a normal shutdown with every file written (an engine check
  on per-thread trace buffers during the global destructors; the engine's own `-trace=cpu` does the same; checked on 5.8.4,
  not on 5.6.1). When this profiler switched the channel on, the process ends with its own code after the engine has shut
  down instead: 0, or with `-GMNetProfilerQuit` in CI mode 1 / 2. A trace someone else started (`-trace=cpu`) still ends with
  777003; the profiler does not change the exit of processes it did not trace (nor of commandlets).
- Replicated data is broken down per object and class (from the trace's network part), not per property; Unreal
  Insights' Networking Insights shows properties for the same trace. The CPU cost of replicating one actor is not separated
  from the net driver's scope.
- A trace stops at `InsightsMaxMB` (2048 MB): later parts of a long session are not broken down.
- Reading a trace needs free memory of about 8 to 9 times its size; with less free memory at the start the trace is
  written in parts (see Unreal Insights), and when even a part cannot be read then, it is not read and the report says so
  (opening it in the profiler window again tries again).
- While a trace is read, the engine's `LogTraceServices` log is muted (UE 5.6 logs GPU timestamps a few microseconds out
  of order as errors and corrects them itself; a pipeline that fails on log errors would fail on every capture). It is put
  back to its start-up level afterwards.
- Byte counts are what the engine counts, including its IP/UDP header estimate, not a packet capture.
