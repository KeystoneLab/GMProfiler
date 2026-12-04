# GM Client Profiler

**English** · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-Hans.md) · [Deutsch](README.de.md) · [Français](README.fr.md)

Frame time, game / render / RHI thread, GPU, draw calls, memory, loading and hitches for Unreal Engine games,
recorded every frame and written as an HTML report you can read in a browser or right in the editor.
The report says in plain words whether the game is fine, where it goes wrong and what to do first.
No setup, no account, no network.

![The overlay while playing](../images/en/client-overlay.png)
<sub>Scene: Lyra Starter Game, an Epic Games sample project (not included).</sub>

Every number is read from the same engine source that `stat unit` and the engine's CSV profiler use, and was checked
frame by frame against them (see [Accuracy](#accuracy)).

- Engines: Unreal Engine 5.4 to 5.8, Windows (Win64). Checked against the engine on 5.6.1 and 5.8.4 in the editor,
  `-game` and packaged games, and on 5.4, 5.5 and 5.7 in the editor and `-game`. Graphics: DirectX 12, DirectX 11 and
  Vulkan (see [Limits](#limits) for what DirectX 11 and 5.4 / 5.5 cannot tell).
  On Linux it builds no code: a Linux dedicated server of a project with it enabled still builds and runs (tested on
  5.8.4 with GM Net Profiler, which measures servers).
- Development tool only: the plugin is excluded from Shipping builds. It opens no network ports and sends nothing anywhere.
- Works alongside GM Net Profiler (different console prefix, hotkeys and overlay corner).
- UE 5.8+: AI assistants (Claude, Cursor, any MCP client) can read your recordings and start one: see [AI assistants (MCP, UE 5.8+)](#ai-assistants-mcp-ue-58).

## Your first report in five minutes

### 1. Turn it on

Install it from Fab, open your project, enable **GM Client Profiler** in **Edit > Plugins** and restart the editor
(or copy the `GMClientProfiler` folder into your project's `Plugins` folder). A **Client** button appears next to **Play**.

![The Client button next to Play](../images/en/client-toolbar.png)

### 2. Open the profiler window

Click **Client** (or **Tools > GM Client Profiler > Open Profiler Window**). It opens as a tab next to the level editor:
the options on the left, the list of reports under them, the report on the right.

![The profiler window](../images/en/client-window.png)

### 3. Record while you play

Click **Start Profiling**, then press **Play** and play the part you want to measure. While it records, the button says
**REC** and the time, and the window shows live figures of the last frames.

![Recording](../images/en/client-recording.png)

Pick **Compact** or **Detailed** under *Overlay in the game view* to see the figures in the game itself: the
frame time against the budget, whether it is within it, and what limits the frame (GPU, game thread...).
Turning the overlay on also starts recording.

### 4. Stop and read the report

Stop playing and click **Stop and Write Report**. The report opens in the window (the same HTML file a browser shows).
Its top answers three questions: **is it fine, where does it go wrong, and what to do first**.

![The report in the profiler window](../images/en/client-report.png)
<sub>Scene: Lyra Starter Game (not included). Measured in the editor; use a packaged Development build for final numbers.</sub>

A few seconds later the report fills in **What took the time**, read from the Unreal Insights trace recorded with it:
which engine scopes held the extra time of each hitch, and where a frame's time goes.

![What took the time](../images/en/client-report-causes.png)

### 5. Change one thing and compare

Follow **What to improve first**, change one thing, then **Record Again** (same map, length and settings) or record the same
route yourself, select both reports with Ctrl+click and **Compare the Two Selected**.

![What to improve first](../images/en/client-report-advice.png)

### Other ways to get a report

| How | What to do |
| --- | --- |
| Every Play session on its own | **Record Every Play Session** (profiler window or **Tools > GM Client Profiler**). Each PIE session is recorded and its report is written when it ends (only PIE frames). |
| While playing | **Ctrl+Shift+F12** starts recording, or stops it and saves the report. **Ctrl+F12** opens the menu in the game. |
| Packaged game or `-game` | See [In a packaged game](#in-a-packaged-game): a button in the corner, a menu, or `-GMClientProfilerReportAfter=60 -GMClientProfilerQuit`. |
| Console | `gm.ClientProfiler.Start`, then `gm.ClientProfiler.Stop` (writes the report). |

Reports are written to `<Project>/Saved/Profiling/GMClientProfiler/` as `<time>_<name>_<map>_<Game|Editor|Server>_<process>.html`
(name and map only when there are any; the map is the one played, also for a capture started in the editor with a Play session in it), with a CSV and a JSON summary next to it. Each recording has a folder of its own, `Captures/<time>_..._<process>/`, with its reports, CSV, JSON summary,
Unreal Insights trace and hitch screenshots; the check's pages are in `Checks/`.

**Give captures a name** ("Boss fight, shadows low") in the profiler window, with `gm.ClientProfiler.CaptureName <text>` or
`-GMClientProfilerName=<text>`: it is shown at the top of the report, in its file name and in the list of reports.

## The menu in the game

**Ctrl+F12** opens a menu over the game, in Play In Editor and in packaged games: stop and save, save a report and go on
recording, add a marker, the overlay, the target frame rate, Unreal Insights, the newest report. Click a line or press its
number; Esc closes it and the game goes on running.

![The menu in the game](../images/en/client-menu.png)
<sub>Scene: Lyra Starter Game (not included).</sub>

## The profiler window

- It opens as a full-size tab next to the level editor.
- If the window is docked somewhere narrow, the options and the list move above the report.
- If a report cannot be written (disk full, no write access), the window says why and where; the recording is kept and
  **Stop and Write Report** tries again.
- First row: Start Profiling, Stop and Write Report, the name of the next reports, markers. If the last capture was stopped
  without a report, Start asks whether to write it first (nothing is thrown away without asking; Record Every Play Session
  writes it on its own).
- Second row, for the report on screen: **Record Again**, **Compare the Two Selected**, Set as Baseline, Compare with Baseline,
  Open in Unreal Insights, Open in Browser, **Make a Zip to Share**, **Delete**, Open Reports Folder.
- On the left the options, almost all as check boxes: Record Every Play Session, overlay, target frame rate, Unreal Insights.
  They are kept for the project and user.
- While recording: a live line with the capture time, the typical (middle) and worst time of the last 120 frames, and the hitch count.
  These are quick live figures; the report is the reference.
- On the left, every report of this project, newest first: from the editor, `-game` and `-server` runs, packaged builds in
  `Saved/StagedBuilds`, and folders added with **Add a Packaged Build...**. Each line shows the name or map, when, what ran,
  how long, the typical fps, the hitches and a coloured dot (blue within budget, yellow over budget at times, red over budget).
  A new report is shown as soon as it is written, unless you picked an older one.
- Under the list, a **note** for the report on screen (what you changed, the route): kept as `<report>.note.txt` and shown in the list.
- **Record Again** records once more under the same conditions as the report on screen (map, length, the settings it started with),
  with it as the baseline, in a standalone game of this project; for a packaged build it copies the launch options instead.
- **Compare the Two Selected** (Ctrl+click two reports): the older is the baseline. Besides the checked figures, the comparison
  draws the frame work of both runs as one chart, every frame sorted from fastest to slowest, so runs of different length compare fairly.
- **Make a Zip to Share** puts the report, its summary, CSV, note and hitch screenshots in one zip next to it (an Unreal Insights
  trace is left out: it can be large). **Delete** removes the selected reports with these files, after asking.
- On the right, the selected report: the same HTML file you would open in a browser, so the numbers are identical.
  **Open in Browser** opens it there (to print or share it). On a platform without the editor's web view, the
  window lists the reports and opens them in your browser.
If the process exits with frames that are not in a report yet, the report is written first (`gm.ClientProfiler.AutoReportOnExit 1`).

The options are also in **Project Settings > Plugins > GM Client Profiler** (**Tools > GM Client Profiler > Options...**).

![The options in Project Settings](../images/en/client-settings.png)

## In a packaged game

Works in every configuration except Shipping (Debug, DebugGame, Development, Test). Nothing has to be set up:

- A **small button in a corner** of the game says that this build can be measured, whether it is recording, and which key
  opens the menu. It is not shown in Play In Editor, in runs with `-unattended` and on servers.
- **Ctrl+F12** opens the **menu** (or click the corner button when the game shows the mouse): start and stop recording, save a report,
  add a marker, figures on the screen, target frame rate, Unreal Insights, open the newest report or its folder.
  Click, or press the number in front of a line; Esc closes it. The game goes on running; while the menu is open the mouse
  belongs to it, afterwards to the game as before.
- **Ctrl+Shift+F12** starts recording, and stops it and saves the report, without the menu.
- **Start recording whenever this game starts** in the menu: from then on starting the game is enough. Closing it normally
  saves the report. What the menu sets is kept in `Options.ini`, in the folder that holds `Captures/`.
- On the command line: `-GMClientProfiler` records from the start, `-GMClientProfilerReportAfter=60 -GMClientProfilerQuit` records 60 s and exits,
  `-GMClientProfilerMenu` opens the menu, `-GMClientProfilerCornerButton=0` hides the button (`=1` shows it everywhere).

Reports are in the packaged game's own folder: `<package>/<Game>/Saved/Profiling/GMClientProfiler/`. The profiler window in the editor
lists those of builds in the project's `Saved/StagedBuilds`; for any other place use **Add a Packaged Build...** there.

## At a glance

The top of every report answers three questions before any table: **is it fine, where does it go wrong, and what to do
first**.

- **State in one word and one sentence**: *Good*, *Over at times* or *Over budget*, with the typical frame work against
  the frame budget as a bar ("Typical frame work 6.6 ms of the 16.7 ms frame budget (60 fps): 40%").
- **The path**: the questions an experienced developer asks, with the answer this capture gave marked and the answers it
  did not give shown small, so the report also teaches the order of the questions. For example *Do frames fit the
  budget? at times not* &rarr; *How do frames go over? hitches (6)* &rarr; *What caused the hitches? loading assets*
  &rarr; *What to do first? Load assets before they are needed* (a link to that advice). A capture that is mostly over
  budget asks *What holds it back?* (GPU, game thread, render thread, RHI thread, or no single unit) instead.
- **The figures that matter most**: typical frame and fps, the slowest 1%, the share over budget, hitches, and how jerky it
  looks (frames that differ a lot from the one before). Every other summary figure is one click away below it.

![At a glance](../images/en/client-report-glance.png)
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
Names are the engine's own scope names: functions, render passes, and actor and component ticks by object name without its
number (`BP_Enemy_C` for `BP_Enemy_C_3`). In the editor the report updates by itself; a packaged game cannot read traces,
so its report says so and the trace is read when that report is opened in the editor's profiler window (with its `.utrace`
next to it). Turn the trace off (`gm.ClientProfiler.Insights 0`, `-GMClientProfilerInsights=0`, or the check box) when only the frame figures matter: it adds a few
percent of work to every frame and writes a few MB per second. The JSON summary has the same under `causes`.

## Checking what costs the time here

**Check What Costs the Time Here** in the profiler window (while playing; or `gm.ClientProfiler.Experiment` in a game's console)
measures by switching things off, one at a time, where you stand:

- **GPU**, with the game paused so the picture stays the same: half resolution, dynamic shadows, Lumen global illumination
  and reflections (when in use), translucency, post-processing, fog, clouds, sky atmosphere, particles, skeletal meshes,
  static meshes, landscape, foliage, ambient occlusion, decals, screen space reflections.
- **Game thread**, with the game running: the ticks of the most common ticking actor classes (player-controlled pawns,
  controllers and game framework actors stay on), then of the most common component classes.

Each switch is measured between two periods with everything on; the change is the difference from their average, and how
much those two differed is shown as the noise. Everything is put back after each one (about a minute in all). The result is
a page in the report list. Switching off shows what something costs here, not how to make it cheaper, and costs overlap.
Not while recording (it would mix into the recording). From the command line: `-GMClientProfilerExperiment=gpu|cpu|all`
(`-GMClientProfilerExperimentAfter=<s>`, default 10, and `-GMClientProfilerQuit` to exit when the page is written).

![The result of a check](../images/en/client-check.png)
<sub>Scene: Lyra Starter Game (not included).</sub>

## Unreal Insights

**Record an Unreal Insights trace** in the profiler window is on by default (`-GMClientProfilerInsights`, or `=<channels>`, on the
command line of a packaged build): a trace starts and stops with every capture, and the report reads it (above). The `.utrace` file is written next to the report, the report names it, and every hitch and marker is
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
  is short** in the profiler window (on by default), or `gm.ClientProfiler.InsightsPartMB` (0 = so, -1 = always one file, N = parts of
  N MB). The moment between two parts (a frame or two) is not in the trace; Open in Unreal Insights opens the first part.
- Exactly the chosen channels are recorded; the state they had before is put back afterwards.
- A trace somebody else is already recording (GM Net Profiler's, the editor's trace button, `-trace=` on the command line) is
  never stopped or restarted. The capture uses it instead: hitches are bookmarked in it, the channels this capture needs
  that it does not record are switched on for the capture (off again afterwards), and the report reads its frames from
  that trace's file (or files). The report names that file; it is not deleted with the report. A trace sent to a trace
  server instead of a file cannot be read afterwards.
- A report written while the capture goes on (`-GMClientProfilerReportAfter` without `-GMClientProfilerQuit`, or a report written from
  the console or menu while still recording) reads its trace when the capture stops (reading takes memory and a CPU core, which would show in the frames
  still being recorded). If the game is closed first, opening the report in the profiler window reads it.
- Tracing adds some cost to every frame. The run settings of the report say whether it was on, so runs with and without
  it are not compared by accident; the frame in which the trace started is kept out of the figures.
- **Copy as launch options** copies the command line that records the same way in a packaged development build or server.

## AI assistants (MCP, UE 5.8+)

On Unreal Engine 5.8 and later the plugin also gives AI assistants (Claude, Cursor, VS Code Copilot or any MCP client)
read access to your recordings through the engine's Model Context Protocol server. Ask in plain words, for example
"Why did my game hitch in the last capture?", "What is the most expensive thing on the game thread?" or
"Did my change make it worse?"; the assistant calls the tools below and answers from your captures.

Set up once:

1. Enable **Model Context Protocol** (Edit > Plugins, Experimental) and restart the editor.
2. Start its server: Project Settings > Plugins > Model Context Protocol > **Auto Start Server**, or start the editor
   with `-ModelContextProtocolStartServer`. It listens on `http://127.0.0.1:8000/mcp` (local connections only).
3. Connect your assistant to that address. Claude Code: `claude mcp add --transport http unreal http://127.0.0.1:8000/mcp`.

The tools are in the toolset `GMClientProfilerToolset` (the engine's tool search lists it under `list_toolsets`):

| Tool | Answers |
|---|---|
| ListCaptures | Recordings, newest first (filter by role: Editor, Game, Client, Server) |
| GetCaptureSummary | Key numbers (p50, p99, 1% low, hitches) and the recommended fixes with their evidence |
| GetHitchCauses | Causes ranked by hitches explained, and per hitch frame the call path down to the scope that grew |
| GetHotPaths | Per thread, the scopes with the most own time, the call tree and time by kind of work |
| GetMetricTimeline | Any per-frame metric (frame, threads, GPU, GC, loads, PSO, memory) over time |
| CompareCaptures | Before/after per metric, regression verdict, warnings when not comparable, comparison page |
| GetRecordingStatus, StartRecording, StopRecording | Record Play In Editor (the assistant asks before recording) |

Hitch call paths and hot paths need a capture recorded with an Unreal Insights trace.

Notes:

- Read-only except recording: the tools read the reports in `Saved/Profiling/GMClientProfiler`; they change nothing else.
- The MCP server and its port belong to Unreal's Model Context Protocol plugin and run only when you enable and start
  it; GM Client Profiler opens no port of its own. Reports never leave your machine unless your assistant sends them.
- On 5.8 the plugin depends on the engine's experimental **Toolset Registry** plugin, which the editor then enables (with
  Python Editor Script Plugin, Editor Scripting Utilities and File Sandbox). To leave them off, remove the
  `GMClientProfilerCoreMCP` and `GMClientProfilerMCP` modules and the `ToolsetRegistry` entry from `GMClientProfiler.uplugin`.
- Editor only, Windows only. UE 5.4 to 5.7 versions of the plugin do not contain the toolset.

## Languages

The editor menus, the profiler window and notifications follow the editor's language. Included: English, Korean,
Japanese, Simplified Chinese, German and French. The in-game overlay uses the same language as reports, whatever languages your game has;
`gm.ClientProfiler.OverlayLanguage en` (or `ko`) picks one. Every HTML report holds all of these languages in one file: the buttons at the top
right switch between them without any script, and the report opens in the language of whoever wrote it (the editor's
language in the editor, the operating system's language in a game or server). CSV and JSON files are always English,
so scripts and CI read the same keys everywhere. The plugin never adds a language to your game's own language list.

## Reading the report

The report starts with a one-line verdict (for example "Within budget" or what limits the frame), the key figures and
links to every part, then **What to improve first** (the three most important pieces of advice in full, the rest one click
away), the frame chart and the hitches. The long tables (every channel, every run setting) come last. A slowest 1% / 0.1%
figure taken from too few frames (under 100 / 1000) is greyed and says so. Then:

- **Run settings** (near the end; one line at the top says whether any changed): the settings that shape the numbers, as they were when the capture started: frame-rate limit,
  VSync, game viewport size, screen percentage, dynamic resolution, anti-aliasing / upscaling method, every scalability
  group, global illumination and reflection method, virtual shadow maps, Nanite, ray tracing. Unchanged neighbours with the
  same value share one row. Every change during the capture is listed with its time and frame (the frame at whose end it was
  first seen), and named in a warning at the top, because figures from before and after a change are not comparable.
  A value that settles within the first second of a capture (a game applying its own settings as it starts) is its start value. A setting that is not
  available yet when the capture starts (no game viewport or net driver yet) is listed with the value it had when it
  first became available, and that time; becoming available or unavailable is not counted as a change. Third-party upscalers
  (DLSS, FSR, XeSS) are not listed: their plugins' console variables differ between versions. The JSON summary has the
  same list under `settings`, each with a stable `id` (the console variable name).
- **Frame work**: frame time minus the time the engine deliberately waited (frame-rate cap, VSync is not separated),
  against the budget from `gm.ClientProfiler.TargetFPS` (default 60). Shows how many frames went over budget and which
  unit (game thread, render thread, RHI thread or GPU) was the limit.
- **Hitches**: every frame longer than `HitchMultiplier` x budget, each with the unit that rose the most above its typical
  value in words ("GPU: 76.6 ms more than usual, reported 4 frames later"). Because the engine reports some units a few frames
  late, the values of every unit can be opened under each hitch for as many rows as its measured delay: game thread in the
  hitch row N, render and RHI thread N .. N+4, GPU N .. N+6. Then the context right after the hitch
  (garbage collection, synchronous loads, async-load flushes, map loads). A hitch so close to the end of the capture
  that its window was not complete is marked with `*`.
  Above the table, **What the hitches had in common** counts the play hitches by what was recorded with them:
  *measured* causes (garbage collection time in the hitch frame, with its share of those hitches' time; synchronous
  package loads; async-load flushes; on UE 5.8+ slow shader pipeline (PSO) creation) and *leads* that were only
  running at the time (PSO compiles in progress, with the share of all other frames in which they ran too; async
  loading), plus how many had nothing recorded, and which unit rose the most above its typical value. A hitch
  counts in every row that applies; leads are worth checking, not proof. The JSON summary has the same under
  `hitchCauses` (stable ids).
  **Unreal Insights**: every hitch (and every marker) is also a bookmark in an Insights trace recorded at the same
  time (`-trace=default`, or `trace.start` in the console). The report says how many hitches are bookmarked and in
  which trace file (the file name only, never its folder), so you can open the trace and jump to them. Without a
  trace it tells you how to record one.
  ![Hitches](../images/en/client-report-hitches.png)

- **Where frames were slow**: the most-played map seen from above, cut into cells (about 32 along the longer side,
  at least 1 m). Each cell is coloured by the typical frame work (middle value) of the frames rendered from there: the hue says how it
  compares with the budget (up to 75%, 100%, 150%, more), the shade where it lies between this capture's fastest and
  slowest cell, so slower areas stand out even when everything is within budget. Hitches are red dots, the route a
  grey line, and the five slowest cells are listed with coordinates you can paste into the editor. A frame's time
  belongs to the frame before the row it is reported in, so it is placed where the camera was for that frame. Needs
  a local player (not on a dedicated server); cells with fewer than 10 frames stay empty.
- **Record again the same way**: the launch options that record the same map, about as long, with the settings this
  capture started with and this report as the baseline (Record Again in the profiler window runs them for this project).
  Settings a game applies itself (its options menu, saved user settings) can override them.
- **What the words mean** (at the end): every statistic and term of the report in plain words.
- **Markers**: labels you added with `gm.ClientProfiler.Marker <text>`.
- **Channels** (folded): average, typical (P50), high (95% of frames at or below, P95), rare high (99%, P99) and peak of every channel, with what it measures and the engine source it is read from.
- **Whole session**: per-time-bucket trends over the whole run (also beyond the in-memory history), e.g. memory growth per
  minute. Each line is fitted over the longest stretch without a map load (a load changes memory in a step, which is
  not growth); it needs at least 2 minutes there. Steady growth (R² at least 0.5; memory at least 1% and 4 MB, times
  5% and 0.5 ms; rising in every quarter of the stretch, so single steps do not count) is also shown at the top of the report as **... kept growing**.

Map loads, the warm-up period (`-GMClientProfilerWarmup=<seconds>`) and frames in which the profiler itself wrote a
report while recording (the menu, `ExportHtml`) are shown but kept out of the budget, hitch and low figures.
Unreal Insights bookmarks are added at hitches and markers, so a trace captured at the same time can be opened at those frames.

## Channels

| Channel | What it is | Engine source |
| --- | --- | --- |
| Frame | Wall-clock frame time, including any frame-rate limiter wait | `FApp::GetCurrentTime() - GetLastTime()`, same raw value as `stat unit` Frame |
| Frame (work) | Frame minus the engine's deliberate wait | Frame - `FApp::GetIdleTime()` |
| Idle (limiter) | Time slept for `t.MaxFPS` or a fixed time step | `FApp::GetIdleTime()` |
| Game thread | Game thread busy time | `GGameThreadTime` (`stat unit` Game) |
| Render thread | Render thread busy time | `GRenderThreadTime` (`stat unit` Draw) |
| RHI thread | RHI thread busy time (when a separate RHI thread runs) | `GRHIThreadTime` (`stat unit` RHIT) |
| GPU | GPU busy time of each GPU frame, every frame exactly once and in order | The engine's GPU frame time history, the values behind `stat unit` GPU |
| Draw calls / Primitives | Draw calls and triangles of a recent frame | `GNumDrawCallsRHI` / `GNumPrimitivesDrawnRHI` (CSV `RHI/DrawCalls`) |
| Dynamic resolution | Primary screen percentage of the frame (only when dynamic resolution is active) | Same call and point as CSV `DynamicResolutionPercentage` |
| Memory (physical / committed), System memory free | Process working set and committed memory, free physical memory | The engine's per-frame memory snapshot |
| GC, Sync package loads, Async load flushes, Map load | Garbage collection time and loading events in the frame | Engine delegates |
| PSO compiles in progress | Shader pipelines (PSOs) compiling or waiting in the background: PSO precaching and recorded pipeline caches | `PipelineStateCache::NumActivePrecacheRequests()` + `GetNumActivePipelinePrecompileTasks()` |
| Slow PSO creations | PSOs the renderer needed right away that took longer than `r.PSO.RuntimeCreationHitchThreshold` (20 ms). UE 5.8+; earlier engines keep the counter private, so it is shown as not measured | `PipelineStateCache::GetPSORuntimeCreationStats()` (CSV `PSO/GraphicsPSOHitch` + `PSO/ComputePSOHitch`) |
| Camera X / Y / Z | Camera position at the end of the frame (cm), in the CSV and for "Where frames were slow"; no statistics | First local player: camera manager, else pawn, else view point |
| Profiler overhead | Time the profiler itself spent in the frame (typically well under 0.05 ms) | Measured around its own sampling |

The engine produces several of these values asynchronously, so a row shows them for an earlier frame. Measured with
one-frame load spikes on UE 5.6 and 5.8: render and RHI thread 2-4 frames, draw calls and primitives 3-4 frames,
GPU about 5 frames (4-6), and 1-3 frames for the GPU cost of a GPU-caused hitch. This is the same delay `stat unit`
and `stat RHI` have; averages and the typical / high values are unaffected, and the hitch table looks far enough ahead for each unit.
Dynamic resolution is written in the row of the frame it was chosen for, as the engine CSV does.

## Console commands and variables

| Command | |
| --- | --- |
| `gm.ClientProfiler.Start` | Start recording every frame |
| `gm.ClientProfiler.Stop` | Stop and write the HTML report |
| `gm.ClientProfiler.Menu` | Open or close the menu in the game |
| `gm.ClientProfiler.Report [frames]` | Print statistics for every channel to the log |
| `gm.ClientProfiler.ExportHtml [path]` / `ExportCsv [path]` | Write the report / every stored frame |
| `gm.ClientProfiler.Marker <text>` | Add a labelled marker at this frame |
| `gm.ClientProfiler.Experiment [gpu\|cpu\|all]` / `ExperimentCancel` | Check what costs the time here by switching things off (above) / stop it |
| `gm.ClientProfiler.CaptureName <text>` | Name the next reports (also `-GMClientProfilerName=<text>`) |

| Variable | Default | |
| --- | --- | --- |
| `gm.ClientProfiler.TargetFPS` | 60 | Frame-rate target the budget comes from (30, 60, 90, 120, ...) |
| `gm.ClientProfiler.HitchMultiplier` | 2 | A frame longer than this many times the budget is a hitch |
| `gm.ClientProfiler.WarmupSeconds` | 0 | Seconds at the start kept out of budget and hitch figures |
| `gm.ClientProfiler.BufferFrames` | 216000 | Most frames a report covers, the newest kept (an hour at 60 fps; older frames still count in Whole session). Memory grows with the capture: (channels + 2) x 8 bytes per frame, about 45 MB for an hour at 60 fps |
| `gm.ClientProfiler.Overlay` | 0 | 0 off, 1 compact, 2 detailed. Turning it on starts recording if nothing is recording; a capture stopped later stays stopped |
| `gm.ClientProfiler.MenuKey` / `RecordKey` | Ctrl+F12 / Ctrl+Shift+F12 | Hotkeys: the menu; start / stop and save |
| `gm.ClientProfiler.OverlayKey` / `OverlayReportKey` | (none) | Hotkeys: cycle the overlay; save a report without stopping |
| `gm.ClientProfiler.CornerButton` | -1 | The button in the corner: -1 = in games not run unattended, 0 = never, 1 = also in Play In Editor |
| `gm.ClientProfiler.OverlayScale` | 1 | Overlay size on top of the game's UI scale (0.5-4). At 1 its text is never drawn smaller than 1:1 pixels, and it never exceeds the viewport |
| `gm.ClientProfiler.OverlayLanguage` | (empty) | Overlay language (`en`, `ko`); empty = the same as reports |
| `gm.ClientProfiler.HitchScreenshots` | 0 | 1 = screenshot after each hitch (at most one per 5 s, 50 per session) |
| `gm.ClientProfiler.Insights` | 1 | 1 = record an Unreal Insights trace with every capture and read it for the report; 0 = no trace |
| `gm.ClientProfiler.InsightsChannels` / `InsightsExtra` | cpu,gpu,frame,log,bookmark,region / (empty) | What the trace records |
| `gm.ClientProfiler.InsightsMaxMB` / `InsightsMaxSeconds` | 2048 / 0 | The trace stops at this size / time (0 = no limit) |
| `gm.ClientProfiler.InsightsNamedEvents` | 0 | 1 = also record every stat scope as a named event |
| `gm.ClientProfiler.InsightsPartMB` | 0 | Trace in parts: 0 = only when the free memory could not read a whole trace, -1 = always one file, N = parts of N MB |
| `gm.ClientProfiler.RecordPIE` | 0 | Same as Record Every Play Session |
| `gm.ClientProfiler.AutoReportOnExit` | 1 | Write unreported frames when the process exits |

## Command line and CI

| Flag | |
| --- | --- |
| `-GMClientProfiler` | Start recording at launch |
| `-GMClientProfilerReportAfter=<seconds>` | Write the report that many seconds after start (implies recording) |
| `-GMClientProfilerQuit` | Exit after that report |
| `-GMClientProfilerCI` | Also write a JSON summary and judge it; with `-Quit` the exit code is 0 (pass) or 1 (fail) |
| | With `-Quit`, exit code 2 means a report file could not be written (no result) |
| `-GMClientProfilerMaxOverBudget=<percent>` | CI limit for frames over budget (default 5) |
| `-GMClientProfilerMaxHitches=<count>` | CI limit for hitches (default 0) |
| `-GMClientProfilerBaseline=<report .json or .html>` | Compare with an earlier report; in CI mode a regression fails the run |
| `-GMClientProfilerMaxRegression=<percent>` | How much worse a checked figure may be than the baseline (default 10) |
| `-GMClientProfilerMaxMemoryGrowth=<MB per minute>` | CI: fail when memory keeps growing faster than this (needs 2 minutes of play without a map load, otherwise the run fails as not checked) |
| `-GMClientProfilerWarmup=<seconds>` | Keep the first seconds out of the judgement |
| `-GMClientProfilerInsights[=<channels>]` | Record an Unreal Insights trace with the capture (`=0`: none; also `InsightsMaxMB=`, `InsightsMaxSeconds=`, `InsightsNamedEvents=`) |
| `-GMClientProfilerExperiment=<gpu\|cpu\|all>` | Run the check of what costs the time (`ExperimentAfter=<s>`, default 10; with `-GMClientProfilerQuit` exit when its page is written) |
| `-GMClientProfilerOverlay=<1|2>` | Show the overlay from the start |
| `-GMClientProfilerMenu` / `-GMClientProfilerCornerButton=<0|1>` | Open the menu at the start / hide or show the corner button |
| `-GMClientProfilerScreenshot` | Save an engine screenshot of the game window with the report |

Example performance gate in a build pipeline:

```
UnrealEditor.exe MyGame.uproject /Game/Maps/Benchmark -game -GMClientProfilerReportAfter=120 ^
  -GMClientProfilerQuit -GMClientProfilerCI -GMClientProfilerWarmup=15 -GMClientProfilerMaxOverBudget=2
```

`-CI`, `-Max*` and `-Quit` need `-ReportAfter`; without it they are ignored and the log says so.

In CI mode the last line of the profiler in the log says it all, for example
`[GM Client Profiler] FAIL: 7.20% of frames over budget (max 5.00%) | report: C:\...\20260101_...html`.

With `-Quit` the report is written first, then the engine shuts down. On a machine whose driver shader cache is still
empty for the game (a first run), the engine finishes every PSO it is still precaching before the process ends, which
can take minutes; it does so without this plugin too. The log says how many are left. Give a CI step enough time, or
run the game once before.

### Comparing with a baseline

Every report writes its JSON summary next to it, so any earlier report can be the baseline. Set it with
`-GMClientProfilerBaseline=<path>`, `gm.ClientProfiler.Baseline <path>`, or **Set as Baseline** in the profiler window
(remembered for the project). Each new report then has a **Compared with baseline** section, and the JSON a `baseline`
object. Figures use play rows only (map loads, warm-up and report writes left out); lower is better:

| Figure | Checked |
| --- | --- |
| Frame work, typical (median) | yes |
| Frame time, 99% within (P99) | yes |
| Slowest 1% of frames, average (1% low) | yes |
| Hitches per minute of play | yes, when it rose by at least 0.5 per minute **and** the run had at least 3 more hitches than the baseline's rate predicts (so one or two hitches in a short run do not fail it) |
| Frames over budget | shown only (a share; small runs swing a lot) |

A checked figure worse by more than `MaxRegression` percent (default 10) is a regression; in CI mode it fails the run
(exit code 1), and so does a baseline that cannot be read. The section also lists what differs between the two runs
(map, build, engine, budget, run settings at the start, settings changed during a run), because such a comparison
may not be fair. **Compare with Baseline** compares the report on screen with the baseline; **Compare the Two Selected** compares any two
written reports. The comparison also draws both runs' frame work, every play frame sorted from fastest to slowest.
Use the same map, route and duration for both runs: short runs are noisy, so give the gate enough play time.

## Markers from game code

The plugin is not part of Shipping builds, so game code must not link against it directly. A marker through the
console works in every configuration without a module dependency (in Shipping the command simply does not exist):

```cpp
#include "HAL/IConsoleManager.h"

#if !UE_BUILD_SHIPPING
IConsoleManager::Get().ProcessUserConsoleInput(TEXT("gm.ClientProfiler.Marker Boss fight starts"), *GLog, nullptr);
#endif
```

## Accuracy

The plugin does not estimate anything: it reads the engine's own values at the point the engine produces them.
It was checked frame by frame against the engine CSV profiler running in the same session, on an empty level,
a stress scene with thousands of objects on screen, and real play in Lyra (5.8, and 5.6 packaged with the Epic Games
Launcher engine):

- Game, render and RHI thread time and memory: identical values in the same frame.
- Draw calls and primitives: every row equals a value the engine CSV recorded within 0-4 rows of it (both read the
  same asynchronously published counter, at different moments).
- GPU: every GPU frame recorded once, in order, checked against an independent reader of the engine's GPU frame history.
  (The engine's own CSV re-reads a single value per frame, so it repeats some GPU frames and misses others; on 5.6 it can also write 0 draw calls for a frame.)
- Frame time: typically within microseconds of the CSV profiler's own frame timer (packaged Lyra 5.6 in play: median
  8 us, 98% of frames within 0.1 ms), with no drift over a session. The two timers cut frames at slightly different
  points, so a single frame next to a hitch can trade a few milliseconds with its neighbour; the running sum stays within 1 ms.
- DirectX 11 and Vulkan as well as DirectX 12 (5.8 editor game and a packaged Lyra 5.6 game): game, render and RHI thread,
  memory and draw calls as above; every GPU frame once and in order (16977 of 16977 under DirectX 11, 6275 of 6275 under
  Vulkan).
- What took the time: the GPU pass times add up to the report's GPU time (5.55 against 5.60 ms in 5.8, 7.85 against 7.93 ms
  in 5.6 with Lumen on async compute). Known problems made on purpose are named: a 25 ms actor tick (every hitch it causes
  is pinned on it), garbage collection, an actor class filling the bandwidth (`Tools/check_recommendations.ps1`). The check
  gives the same answer from the other side: switching off that actor's ticks saves 25.3 ms, and switching off the clouds
  saves what the trace measured for their pass (1.34 against 1.32 ms) (`Tools/check_experiment.ps1`).

## Limits

- UE 5.8 engine issue: a packaged Development or Test game, client or server that recorded the Unreal Insights `cpu` channel
  ends with exit code 777003 instead of 0 when it is closed, after a normal shutdown with every file written (an engine check
  on per-thread trace buffers during the global destructors; the engine's own `-trace=cpu` does the same; checked on 5.8.4,
  not on 5.6.1). When this profiler switched the channel on, the process ends with its own code after the engine has shut
  down instead: 0, or with `-GMClientProfilerQuit` in CI mode 1 / 2. A trace someone else started (`-trace=cpu`) still ends with
  777003; the profiler does not change the exit of processes it did not trace (nor of commandlets).
- The trace reading names scopes the engine records: a cost inside one scope without its own (a long Blueprint function
  called from a tick) shows as that tick; `InsightsNamedEvents` adds every stat scope (more detail, more cost). A trace stops
  at `InsightsMaxMB` (2048 MB, minutes of play): hitches after that say "not in the trace". Reading a trace needs free memory
  of about 8 to 9 times its size (measured: a 1346 MB trace took 10.7 GB while it was read, then it is freed); with less
  free memory at the start the trace is written in parts (see Unreal Insights), and when even a part cannot be read then,
  it is not read and the report says so (opening it in the profiler window again tries again).
- While a trace is read, the engine's `LogTraceServices` log is muted (UE 5.6 logs GPU timestamps a few microseconds out
  of order as errors and corrects them itself; a pipeline that fails on log errors would fail on every capture). It is put
  back to its start-up level afterwards.
- The check switches things off in the running game: a feature that something else depends on (clouds and the sky
  atmosphere) shows both costs, and game logic can behave differently while ticks are off.
- VSync wait is included in Frame, not shown separately.
- Render and RHI thread time (as in `stat unit`) still contain time those threads waited for the GPU. The verdict and the
  advice therefore check the GPU, then the RHI thread, before the threads that feed them; confirm a GPU limit by lowering
  `r.ScreenPercentage` for a moment.
- DirectX 11: the engine times the GPU from the end of one frame to the end of the next (idle time included), and the
  driver holds the render and RHI threads while the GPU is behind, so all three are about as long as the frame whatever
  limits it (measured in 5.8 with a load put on each in turn; 5.6 times the GPU the same way). The game thread time is
  still exact. The verdict then says
  "render thread, RHI thread or GPU" rather than guess one, and a hitch is never pinned on one of the three by those times.
  With the trace (on by default) the report then finds out which: the GPU's passes in the trace are its real work (without
  the time it stood idle or waited at the present), and once the GPU is ruled out the render and RHI thread times no longer
  hold its waits. Measured with a load on each in turn (5.8): the trace named the render thread, the RHI thread and the GPU
  correctly; the GPU's passes came to 9.8-12.1 ms where DirectX 12 measured 9.2-10.1 ms of GPU work in the same scene. Without
  a trace, the advice says how to find out (DirectX 12, or `r.ScreenPercentage`). The values themselves still equal `stat unit`'s.
- Vulkan: in some frames the engine does not publish a new render thread time (seen in about a quarter of the frames
  while pipelines were being compiled); those rows are left empty rather than repeating the last value.
- With GM Net Profiler installed too, each product's Profiler overhead channel shows only its own cost; the total is the sum
  (measured in Lyra 5.8: about 7 + 6 us per frame). Both read identical frame values.
- UE 5.4 and 5.5: the engine's trace has no GPU passes there, so *What took the time* shows no GPU part, and under DirectX 11
  the render side is not split from the GPU (the report says *not measured*). Under Vulkan these engines publish a GPU time
  only in a few frames; the report then shows GPU as not measured and says what to try (`-dx12`; on 5.4 also
  `r.Vulkan.UseCmdBufferTimingForGPUTime=1`).
- No data on a dedicated server or with `-nullrhi` for rendering channels (the engine computes them only while drawing a viewport). Use GM Net Profiler on servers.
