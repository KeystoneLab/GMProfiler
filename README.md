# GM Profiler

Documentation and support for two Unreal Engine plugins sold on Fab by **dgaplove**.

![The overlay while playing](images/en/client-overlay.png)
<sub>Scene: Lyra Starter Game, an Epic Games sample project (not included).</sub>

| Plugin | What it measures | Manual |
| --- | --- | --- |
| **GM Client Profiler** | Frame time, game / render / RHI thread, GPU, draw calls, memory, loading and hitches, written as an HTML report that says what to improve first | [English](GMClientProfiler/README.md) · [한국어](GMClientProfiler/README.ko.md) · [日本語](GMClientProfiler/README.ja.md) · [简体中文](GMClientProfiler/README.zh-Hans.md) · [Deutsch](GMClientProfiler/README.de.md) · [Français](GMClientProfiler/README.fr.md) |
| **GM Net Profiler** | Server tick breakdown and network traffic for multiplayer projects (dedicated or listen server, client, PIE) | [English](GMNetProfiler/README.md) · [한국어](GMNetProfiler/README.ko.md) · [日本語](GMNetProfiler/README.ja.md) · [简体中文](GMNetProfiler/README.zh-Hans.md) · [Deutsch](GMNetProfiler/README.de.md) · [Français](GMNetProfiler/README.fr.md) |

- Unreal Engine 5.4 to 5.8, Windows (Win64); GM Net Profiler also on a Linux dedicated server (tested on 5.8.4).
- Development tools: excluded from Shipping builds, they open no network ports and send nothing anywhere.
- The editor window, the in-game overlay and the reports come in English, Korean, Japanese, Simplified Chinese, German and French.
  The translations of the plugins and of these pages have not been reviewed by native speakers yet; the English pages are the reference.

This repository holds documentation only. The plugin source is delivered through Fab.

## Support

- **Bug reports and questions:** [open an issue](https://github.com/KeystoneLab/GMProfiler/issues/new/choose).
  Search the [existing issues](https://github.com/KeystoneLab/GMProfiler/issues?q=is%3Aissue) first: your question may already be answered.
  Any of the six languages is fine.
- **Email:** dgaplove123@gmail.com (for things you prefer not to post publicly).

Please include in a report:

1. The plugin and its version (Edit > Plugins), the Unreal Engine version and the graphics API (DirectX 12 / 11, Vulkan).
2. How you recorded: editor Play (PIE), editor `-game`, or a packaged game (Development / DebugGame).
3. What you expected and what happened. The report's HTML file or the `Saved/Logs` log helps a lot.

Issues are public. Before attaching a report or log, check it for anything you do not want to share
(project or map names, paths). GM Net Profiler hides player addresses in reports by default.

## 한국어

Fab 에서 판매하는 언리얼 엔진 플러그인 두 개(GM Client Profiler, GM Net Profiler)의 문서와 지원 창구입니다.
위 표에서 한국어 설명서를 보실 수 있습니다(원어민 검토 전 번역이며 영어판이 기준입니다). 문의·버그 신고는
[Issues](https://github.com/KeystoneLab/GMProfiler/issues/new/choose) 나 위 이메일로 보내 주세요. 한국어로 쓰셔도 됩니다.
