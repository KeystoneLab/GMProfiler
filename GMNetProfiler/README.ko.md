# GM Net Profiler

[English](README.md) · **한국어** · [日本語](README.ja.md) · [简体中文](README.zh-Hans.md) · [Deutsch](README.de.md) · [Français](README.fr.md)

> **번역 안내:** 이 페이지는 영어 원문을 번역한 것으로, 아직 원어민 검토를 거치지 않았습니다. 어색하거나 틀린 곳이 있으면 [영어 원문](README.md)이 기준입니다. [Issues](https://github.com/KeystoneLab/GMProfiler/issues)로 알려 주시면 고치겠습니다.

언리얼 엔진 멀티플레이 게임의 서버 틱 비용과 네트워크 트래픽: 넷 수신, 액터 틱, 넷 송신으로 나눈 월드 틱, 프레임당
바이트와 패킷, 패킷 손실, 왕복 시간, 대역폭이 바닥난 연결. 서버(또는 클라이언트)에서 매 프레임 기록해 HTML 리포트로
씁니다. 설정, 계정, 추가 포트가 필요 없습니다.

![A listen server with two clients, the overlay on the server's window](../images/ko/net-overlay.png)
<sub>장면: Lyra Starter Game, Epic Games 샘플 프로젝트(상품에 포함되지 않음).</sub>

모든 수치는 엔진 자신의 카운터(`UNetDriver`, `UNetConnection`, 월드 틱 델리게이트)에서 읽으며, 한쪽이 보낸 것과 다른 쪽이
받은 것을 비교해 확인했습니다([정확도](#정확도) 참고).

- 엔진: Unreal Engine 5.4 ~ 5.8, Windows(Win64) 서버와 클라이언트. 5.6.1 과 5.8.4(아래)에서, 그리고 5.4, 5.5, 5.7 에서는
  에디터로 실행한 서버와 클라이언트로 확인했습니다. 일반 리플리케이션을 쓰며 특정 네트워킹 시스템에 의존하지 않습니다.
  - 패키지한 데디케이티드 서버(`<Game>Server.exe`): 5.8.4 에서 시험.
  - Linux: **5.8.4** 의 패키지한 **데디케이티드 서버** 만 시험했습니다(WSL 2 의 Ubuntu 26.04, Windows 클라이언트). Linux 게임
    클라이언트와 다른 엔진 버전의 Linux 서버는 시험하지 않았습니다. 패키지한 서버는 자기 트레이스를 읽지 않습니다. 리포트
    폴더를 Windows 로 복사해 에디터에서 리포트를 여세요(리포트에 그렇게 나옵니다).
  - 5.6.1: 에디터 바이너리로 실행한 데디케이티드 서버(`UnrealEditor <Project>.uproject <Map> -server`)와 패키지한 리슨 서버.
    패키지한 데디케이티드 서버는 그곳에서 빌드하지 않았습니다. 소스에서 빌드한 엔진이 필요합니다(아래 참고).
- 개발용 도구 전용: Shipping 빌드에는 들어가지 않습니다. 포트를 열지 않고 어디로도 아무것도 보내지 않습니다. 데디케이티드
  서버는 로컬에서 기록하고 리포트를 디스크에 씁니다.
- GM Client Profiler 와 함께 쓸 수 있습니다(콘솔 접두어, 단축키, 오버레이 위치가 다름).
- UE 5.8+: AI 도우미(Claude, Cursor 등 MCP 클라이언트)가 측정 결과를 읽고 월 서버 비용을 추정할 수 있습니다: [AI 도우미 (MCP, UE 5.8+)](#ai-도우미-mcp-ue-58) 참고.

## 5분 만에 첫 리포트

### 에디터에서(리슨 서버 또는 클라이언트, 에디터에서 플레이)

1. Fab 에서 설치하고 프로젝트를 연 뒤, **편집 > 플러그인** 에서 **GM Net Profiler** 를 켜고 에디터를 다시 시작합니다
   (또는 `GMNetProfiler` 폴더를 프로젝트의 `Plugins` 폴더에 복사). **플레이** 옆에 **Net** 버튼이 생깁니다.
2. **Net** 을 누릅니다(또는 **툴 > GM Net Profiler > 프로파일러 창 열기**).

   ![The profiler window](../images/ko/net-window.png)

3. 플레이 옵션을 네트워크 모드로 정하고(예: 플레이어 2명 이상으로 **리슨 서버로 플레이**), **프로파일링 시작** 을 누른 뒤
   **플레이** 합니다. 단일 프로세스 PIE 에서는 서버 월드만 따라갑니다. 오버레이(오른쪽 위)는 서버의 창에 나옵니다.
4. 플레이를 멈추고 **중지하고 리포트 쓰기** 를 누릅니다. 리포트가 창에 나옵니다: 서버의 틱이 예산 안에 드는지,
   플레이어 한 명이 얼마를 더하는지, 플레이어당 얼마나 보내는지, 무엇부터 하면 되는지.

   ![The report in the profiler window](../images/ko/net-report.png)
   <sub>장면: Lyra Starter Game(포함되지 않음). 에디터에서 측정한 값이며, 최종 수치는 패키지한 Development 빌드로 측정하세요.</sub>

### 데디케이티드 서버에서

서버 명령줄에 `-GMNetProfilerReportAfter=300 -GMNetProfilerQuit` 를 붙입니다. 5분 기록하고
`<Project>/Saved/Profiling/GMNetProfiler/Captures/<시각>_..._<프로세스>/` (기록마다 폴더 하나, 트레이스도 같은 곳)에 리포트를 쓴 뒤 종료합니다. 서버를 계속 돌리려면 `-Quit` 를 빼세요.
`-GMNetProfiler` 만 쓰면 리포트를 쓸 때까지 기록합니다. 리포트는 에디터의 프로파일러 창에서 여세요(같은 프로젝트에서
`-server` 로 실행한 서버, `Saved/StagedBuilds` 의 빌드, **패키지 빌드 추가...** 로 추가한 폴더의 리포트를 보여 줍니다).

패키지한 데디케이티드 서버는 Server 타깃이며, 언리얼 엔진은 소스에서 빌드한 엔진으로만 이것을 빌드합니다(Epic Games
런처 엔진으로는 안 됨). `GMNetProfiler` 폴더를 프로젝트의 `Plugins` 폴더에 복사하고 그 엔진으로 서버를 패키지하세요.
그런 엔진이 없다면 에디터 바이너리로 `-server` 를 붙여 서버를 실행하세요(플래그는 같음). 트래픽 수치는 패키지한 서버와
같고, CPU 시간은 더 깁니다([정확도](#정확도) 참고).

### 다른 방법

프로파일러 창의 **모든 플레이 세션 기록**, 플레이 중 **Ctrl+Shift+F11** 로 기록 시작 또는 멈추고 저장, 게임 안 메뉴는
**Ctrl+F11**, 콘솔에서는 `gm.NetProfiler.Start` / `gm.NetProfiler.Stop`.
서버가 리포트에 아직 안 들어간 프레임을 가진 채 정상 종료하면 먼저 리포트를 씁니다.
기록 이름은 `-GMNetProfilerName=<텍스트>` 또는 `gm.NetProfiler.CaptureName`. 프로파일러 창(맵, 길이, 끊김이 나오는 목록,
메모, 다시 측정, 두 리포트 비교, 공유용 zip, 삭제)은
[GM Client Profiler](../GMClientProfiler/README.ko.md#프로파일러-창) 와 같습니다.

![The network part of a report](../images/ko/net-report-network.png)
<sub>장면: Lyra Starter Game(포함되지 않음).</sub>

## 패키지 게임에서

Shipping 을 뺀 모든 구성(Debug, DebugGame, Development, Test)에서 동작합니다. 따로 설정할 것은 없습니다.

- 게임 **구석의 작은 버튼** 이 이 빌드를 측정할 수 있다는 것, 기록 중인지, 어떤 키로 메뉴를 여는지 알려 줍니다.
  에디터에서 플레이와 `-unattended` 실행에서는 나오지 않습니다. 데디케이티드 서버는 화면이 없으니 명령줄을 쓰세요(위).
- **Ctrl+F11** 로 **메뉴** 를 엽니다(게임이 마우스를 보여 줄 때는 구석의 버튼을 클릭해도 됨): 기록 시작과 중지, 리포트 저장,
  마커, 화면의 수치, 목표 프레임 속도, Unreal Insights, 가장 최근 리포트나 그 폴더 열기.
  클릭하거나 줄 앞의 번호를 누릅니다. Esc 로 닫습니다. 게임은 계속 진행되며, 메뉴가 열려 있는 동안 마우스는
  메뉴가 쓰고, 닫으면 전처럼 게임이 씁니다.
- **Ctrl+Shift+F11** 은 메뉴 없이 기록을 시작하거나, 멈추고 리포트를 저장합니다.
- 메뉴의 **이 게임을 실행할 때마다 기록 시작**: 그 뒤로는 게임을 켜기만 하면 됩니다. 정상적으로 끄면 리포트가
  저장됩니다. 메뉴에서 정한 것은 `Captures/` 가 있는 폴더의 `Options.ini` 에 저장됩니다.
- 명령줄: `-GMNetProfiler` 는 시작부터 기록, `-GMNetProfilerReportAfter=60 -GMNetProfilerQuit` 는 60초 기록 후 종료,
  `-GMNetProfilerMenu` 는 메뉴 열기, `-GMNetProfilerCornerButton=0` 은 버튼 숨기기(`=1` 은 어디서나 표시).

리포트는 패키지 게임 자신의 폴더 `<package>/<Game>/Saved/Profiling/GMNetProfiler/` 에 있습니다. 에디터의 프로파일러 창은
프로젝트 `Saved/StagedBuilds` 의 빌드 리포트를 보여 줍니다. 다른 위치는 창에서 **패키지 빌드 추가...** 를 쓰세요.

## 한눈에 보기

모든 리포트의 맨 위는 표보다 먼저 세 가지 질문에 답합니다: **괜찮은가, 어디서 문제가 생기나, 무엇부터 하면 되나**.
데디케이티드 서버에서는 프레임과 fps 가 아니라 틱과 틱 예산으로 말합니다.

- **한 단어와 한 문장의 상태**: *여유 있음*, *가끔 넘음*, *예산 초과*. 보통 틱 작업을 틱 예산과 막대로 비교합니다
  ("보통 틱 작업 4.4 ms / 틱 예산 33.3 ms (30 Hz): 13%").
- **경로**: 경험 많은 개발자가 묻는 순서의 질문들. 이번 기록이 준 답은 강조하고 나오지 않은 답은 작게 보여 줍니다:
  *틱이 예산 안에 드나?* &rarr; *얼마나 여유가 있나?* 또는 *틱이 어떻게 넘나?* &rarr; *먼저 할 일은?*(그 조언으로 가는 링크).
- **가장 중요한 수치**: 보통 틱 작업, 가장 느린 1% 의 틱, 예산을 넘은 비율, 끊김, 그리고 서버 자신의 데이터로 본
  **플레이어 1명당 추가** 되는 월드 틱(예산 안에 들어가는 플레이어 수 추정 포함: 측정한 가장 많은 플레이어 수부터의 직선이며,
  측정한 플레이어가 2명 이상일 때만, 측정한 것의 4배까지만 보여 줌), **플레이어당 송신**, **아무도 안 보는 일**(아래).
  다른 요약 수치는 한 번 클릭으로 볼 수 있습니다.

![At a glance](../images/ko/net-report-glance.png)
<sub>장면: Lyra Starter Game(포함되지 않음).</sub>

## 먼저 고치면 좋은 것

모든 리포트는 그 리포트의 수치에서 나온 조언으로 시작하며, 중요한 것이 먼저입니다. 각 항목은 근거가 된 수치를 적고,
그것이 **측정됨** 인지 **확인해 볼 만함** 일 뿐인지 밝힙니다. 수치로 알 수 있으면 개선해서 얻을 수 있는 최대치도
알려 줍니다(예: 그다음에 어느 유닛이 한계가 되는지). 문제가 없으면 남는 시간과 함께 그렇다고 말합니다. 아래의 주의
사항은 수치를 오해하게 만들 수 있는 것을 알려 줍니다(에디터에서 측정, 짧은 기록, 기록 중 설정 변경). 조언은 여러분의
코드를 볼 수 없습니다. 하나를 바꾸고 같은 경로를 다시 기록해 기준과 비교하세요. JSON 요약에도 같은 내용이
`recommendations`(고정 id)로 들어 있습니다.

## 무엇이 시간을 썼나 (트레이스)

모든 기록은 기본으로 Unreal Insights 트레이스를 남기고, 리포트를 쓴 직후 백그라운드에서 그 트레이스를 읽습니다
(몇 분 플레이에 몇 초). 그러면 리포트가 **무엇이 시간을 썼나** 구역과 함께 다시 쓰이고, 해당 조언 아래에 한 줄
("게임 스레드에서 자기 시간이 가장 많은 것: `BP_Enemy_C` 3.2 ms ...")이, 끊김 표의 각 줄 아래에는 그 끊김의 늘어난
시간을 차지한 범위의 사슬이 붙습니다.

- **끊김: 늘어난 시간을 차지한 것**: 플레이 중 끊김마다, 보통 프레임보다 일이 가장 많이 늘어난 스레드(게임, 렌더,
  태스크 스레드 또는 GPU), 그리고 그 대부분을 담은 가장 안쪽 범위. 묶어서 보여 주므로 "끊김 22개 중 22개:
  `UWorld_Tick` &rsaquo; `ConditionalCollectGarbage`" 같은 것이 눈에 띕니다.
- **한 프레임의 시간이 어디에 쓰이나**: 게임 스레드, 렌더 스레드, 태스크 스레드, GPU 패스를 가장 큰 범위들의 트리로,
  프레임당 평균과 가장 큰 자기 시간과 함께 보여 줍니다. GPU 패스 시간은 GPU 가 실제로 일한 시간만 셉니다(합치면 리포트의
  GPU 수치가 됩니다). 비동기 컴퓨트는 그래픽 큐 옆에 표시합니다.
- **작업 종류별**: 게임 스레드와 태스크 스레드 각각의 자기 시간을 메모리 정리(GC)와 로딩, 애니메이션, 물리, 이동,
  네트워킹, AI 와 내비게이션, 이펙트와 사운드, UI, 블루프린트 스크립트, 기타로 나누고 각각의 가장 큰 범위를 보여 줍니다.
  범위 이름(`ABP_...`, `CharacterMovement`, `NetDriver`, `Niagara`...)으로 나눈 대략적인 구분이라, 액터나 컴포넌트
  클래스 이름으로 된 범위는 무슨 일을 하든 기타로 셉니다.
- **가장 느린 GPU 프레임**: GPU 프레임 중 가장 느린 5% 에서 보통 프레임보다 무엇이 늘었는지.
- **연결별 복제 객체**(트레이스의 네트워크 부분): 연결마다 어떤 클래스와 어떤 개별 객체가 보낸 데이터를 채웠는지(액터는
  컴포넌트와 하위 객체를 포함해 셈), 그리고 가장 바빴던 1초를 무엇이 채웠는지. 트레이스는 패킷 내용을 세고, 네트워크
  구역의 엔진 바이트 수에는 패킷마다 UDP/IP 헤더도 들어 있습니다.

이름은 엔진 자신의 범위 이름입니다: 함수, 렌더 패스, 그리고 번호를 뺀 객체 이름으로 된 액터와 컴포넌트 틱
(`BP_Enemy_C_3` 이면 `BP_Enemy_C`). 에디터에서는 리포트가 알아서 갱신됩니다. 패키지 게임은 트레이스를 읽을 수 없으므로
리포트가 그렇게 알려 주고, 그 리포트를 에디터의 프로파일러 창에서 열 때(옆에 `.utrace` 가 있으면) 트레이스를 읽습니다.
프레임 수치만 필요하면 트레이스를 끄세요(`gm.NetProfiler.Insights 0`, `-GMNetProfilerInsights=0`, 또는 체크 박스).
트레이스는 매 프레임 몇 퍼센트의 일을 더하고 초당 몇 MB 를 씁니다. JSON 요약에도 같은 내용이 `causes` 로 들어 있습니다.

## 서버에서 아무도 안 보는 일

데디케이티드 서버에는 화면도 소리도 없습니다. 엔진은 평소의 함수로 시작한 것은 이미 서버에서 건너뜁니다: 사운드
(`UGameplayStatics`), 라이브러리로 스폰한 Niagara 와 Cascade 시스템, Niagara 활성화, Cascade 업데이트, 클로스, 위젯
컴포넌트, 스켈레탈 메시 물리(각각 설정으로 다시 켜지 않는 한). 그래도 돌아가는 것, 그리고 **서버에서 아무도 안 보는 일**
구역(데디케이티드 서버 월드만)이 보여 주는 것:

- **애니메이션**: 서버가 애니메이션을 틱한 스켈레탈 메시를 액터 틱 직후에 정확히 셉니다(`PoseTickedThisFrame`). 액터 클래스와
  컴포넌트별로, 그 `Visibility Based Anim Tick Option` 과 함께:
  `AlwaysTickPoseAndRefreshBones` 는 매 틱 애니메이션하고 모든 본을 계산, `AlwaysTickPose`(모든 `ACharacter` 의 기본값)는
  매 틱 애니메이션, `OnlyTickMontages...` 는 몽타주가 재생될 때만, `OnlyTickPoseWhenRendered` 는 서버에서는 하지 않음.
  Lyra 5.8 측정(패키지 데디케이티드 서버, L_Expanse): 애니메이션이 서버 게임 스레드에서 틱당 약 1.2 ms, 일의 약 28% 를
  차지했습니다. 서버가 포즈를 필요로 하는 곳(본에 대한 피격 판정, 게임플레이 소켓, 애니메이션 그래프의 루트 모션,
  게임플레이를 움직이는 노티파이)에서는 그대로 두세요.
- 서버 월드의 **이펙트와 사운드 컴포넌트**(Niagara, Cascade, 오디오, 데칼, 위젯): 몇 개가 있었고 틱했는지, 서버에서
  업데이트된 Cascade 시스템(`bUpdateOnDedicatedServer`), 그리고 기록 중에 몇 개가 **생성** 되었는지를 소유 액터 클래스별로.
  엔진은 그것들이 보여 주거나 재생할 것을 버리지만, 생성과 그 주변 로직의 비용은 그대로 듭니다. 멀티캐스트 RPC 도
  서버에서 실행됩니다.
- 서버에서 **스폰된 액터** 를 클래스별로. 리플리케이트하지 않으면서 이펙트나 사운드 컴포넌트를 가진 클래스는 표시합니다
  (아마 클라이언트만 필요한 이펙트).
- 리포트를 쓸 때 **서버 메모리의 에셋**: 사운드, 텍스처, Niagara 와 Cascade 시스템의 수와 크기. 그래픽이나 오디오가 없는
  패키지 서버는 그 데이터를 로드하지 않으므로 크기가 보통 0 에 가깝습니다. 에디터에서는 에디터 자신의 에셋도 포함됩니다.

각 발견은 무엇을 바꿀지와 언제 그대로 둘지를 담은 조언(*확인해 볼 만함*)이 됩니다. 트레이스가 있으면 그 종류의 일이 틱당
얼마나 걸렸는지도 조언에 나옵니다. 둘러보기는 서버의 액터 틱 직후 2초마다 돌며 자기 비용을 잽니다(시험에서 한 번에 약
0.05 ms). 이펙트 컴포넌트는 기록하는 동안에만 설치되는 객체 생성 리스너로 셉니다. JSON 요약에도 같은 내용이
`serverWork` 로 들어 있습니다.

## 여기서 무엇이 시간을 쓰는지 확인

프로파일러 창의 **여기서 무엇이 시간을 쓰는지 확인**(플레이 중. 게임 콘솔에서는 `gm.NetProfiler.Experiment`)은
서 있는 자리에서 하나씩 꺼 보며 측정합니다.

- **GPU**(화면이 그대로이도록 게임을 일시 정지한 채): 해상도 절반, 동적 그림자, Lumen 글로벌 일루미네이션과
  반사(쓰고 있을 때), 반투명, 포스트 프로세싱, 안개, 구름, 하늘 대기, 파티클, 스켈레탈 메시, 스태틱 메시, 랜드스케이프,
  폴리지, 앰비언트 오클루전, 데칼, 스크린 스페이스 반사.
- **게임 스레드**(게임을 진행한 채): 가장 흔한 틱 액터 클래스들의 틱(플레이어가 조종하는 폰, 컨트롤러, 게임 프레임워크
  액터는 켜 둠), 그다음 가장 흔한 컴포넌트 클래스들의 틱.

각 스위치는 모든 것이 켜진 두 구간 사이에서 측정합니다. 변화는 두 구간 평균과의 차이이고, 두 구간끼리의 차이는
잡음으로 보여 줍니다. 하나씩 끝날 때마다 모두 되돌립니다(전체 약 1분). 결과는 리포트 목록의 페이지 하나입니다.
꺼 보는 것은 그것이 여기서 얼마나 드는지를 보여 줄 뿐, 어떻게 줄이는지는 알려 주지 않으며, 비용은 서로 겹칩니다.
기록 중에는 할 수 없습니다(기록에 섞이므로). 명령줄: `-GMNetProfilerExperiment=gpu|cpu|all`
(`-GMNetProfilerExperimentAfter=<초>`, 기본 10, 페이지를 쓰면 끝내려면 `-GMNetProfilerQuit`).

## Unreal Insights

프로파일러 창의 **Unreal Insights 트레이스 남기기** 는 `net` 채널과 함께 기본으로 켜져 있습니다(패키지 빌드나 서버의
명령줄에서는 `-GMNetProfilerInsights` 또는 `=<채널>`). 트레이스는 매 기록과 함께 시작하고 멈추며, 리포트가 그것을
읽습니다(위). `.utrace` 파일은 리포트 옆에 저장되고, 리포트가 그 이름을 알려 주며, 모든 끊김과 마커가 북마크로 들어갑니다.
**Unreal Insights 로 열기** 는 화면의 리포트의 트레이스를 엽니다.

- **무엇을**: 자주 쓰는 채널의 체크 박스, 빠른 선택(가볍게, 보통, 로딩, 렌더링, 네트워크), 프로세스의 다른 모든 채널은
  **그 밖의 채널** 아래, 그리고 직접 적는 목록(`-trace=` 처럼 채널이나 프리셋). 기록할 수 없는 이름은 바로 그 자리에
  표시됩니다. 시작할 때만 켤 수 있다고 표시된 채널(메모리 할당)은 대신 명령줄의 `-trace=` 가 필요합니다.
- **얼마나**: 가장 큰 파일(기본 2048 MB)과 가장 긴 시간. 한도에 닿으면 트레이스만 멈추고 기록은 계속됩니다.
- **조각**: 트레이스를 읽으려면 트레이스 1 MB 당 약 9 MB 의 메모리가 필요합니다. 시작할 때의 여유 메모리로 한도만큼
  큰 트레이스를 읽을 수 없으면 트레이스를 조각으로 나눠 씁니다(`trace.utrace`, `trace.part2.utrace`, ...). 각 조각은
  읽을 수 있을 만큼 작고, 리포트는 차례로 읽습니다(측정: 128 MB 조각으로 나눈 682 MB 트레이스를 약 1.3 GB 메모리로
  읽었고, 같은 장면을 한 파일로 기록한 것과 수치가 같았습니다). 메모리가 충분하면 한 파일입니다. 프로파일러 창의
  **메모리가 부족하면 트레이스를 조각으로 나누기**(기본 켜짐) 또는 `gm.NetProfiler.InsightsPartMB`(0 = 그렇게, -1 = 항상
  한 파일, N = N MB 조각). 두 조각 사이의 순간(한두 프레임)은 트레이스에 없습니다. Unreal Insights 로 열기는 첫 조각을 엽니다.
- 고른 채널만 정확히 기록하고, 원래 상태는 끝난 뒤 되돌립니다.
- 다른 누군가가 이미 기록 중인 트레이스(GM Client Profiler, 에디터의 트레이스 버튼, 명령줄의 `-trace=`)는 절대 멈추거나
  다시 시작하지 않습니다. 대신 그 트레이스를 씁니다. 끊김을 그 안에 북마크하고, 이 기록에 필요한데 그 트레이스가
  기록하지 않는 채널(`net`)은 기록하는 동안만 켜고(끝나면 다시 끔), 리포트는 그 트레이스 파일(들)에서 프레임과 액터 클래스별
  바이트를 읽습니다. 리포트가 그 파일 이름을 알려 주며, 리포트를 지워도 그 파일은 지우지 않습니다.
  파일이 아니라 트레이스 서버로 보낸 트레이스는 나중에 읽을 수 없습니다.
- 기록이 계속되는 중에 쓴 리포트(`-GMNetProfilerReportAfter` 를 `-GMNetProfilerQuit` 없이 쓴 경우처럼 계속 도는 서버)는
  기록이 멈출 때(`gm.NetProfiler.Stop`) 트레이스를 읽습니다. 읽는 데 메모리와 CPU 코어 하나를 쓰므로 아직 기록 중인
  프레임에 드러나기 때문입니다. 그 전에 서버를 닫았다면 프로파일러 창에서 그 리포트를 열 때 읽습니다.
- 트레이스는 매 프레임 비용을 조금 더합니다. 리포트의 실행 설정에 켜져 있었는지가 나오므로, 켠 실행과 끈 실행을
  실수로 비교하지 않게 됩니다. 트레이스가 시작된 프레임은 수치에서 뺍니다.
- **실행 옵션으로 복사** 는 패키지한 Development 빌드나 서버에서 똑같이 기록하는 명령줄을 복사합니다.

## AI 도우미 (MCP, UE 5.8+)

Unreal Engine 5.8 이상에서는 엔진의 Model Context Protocol 서버를 통해 AI 도우미(Claude, Cursor, VS Code Copilot 등
MCP 클라이언트)가 측정 결과를 읽을 수 있습니다. "동접 2,000명이면 한 달 서버비가 얼마야?", "플레이어마다 가장 많이
보내는 리플리케이션 클래스는?", "이번 수정으로 연결당 바이트가 줄었어?"처럼 물으면 도우미가 아래 툴을 불러 측정
결과로 답합니다.

처음 한 번 설정:

1. **Model Context Protocol** 플러그인을 켜고(편집 > 플러그인, Experimental) 에디터를 다시 시작합니다.
2. 서버를 시작합니다: 프로젝트 설정 > 플러그인 > Model Context Protocol > **Auto Start Server**, 또는 에디터를
   `-ModelContextProtocolStartServer` 로 실행. 주소는 `http://127.0.0.1:8000/mcp` 이며 이 PC 안의 연결만 받습니다.
3. 도우미를 이 주소에 연결합니다. Claude Code: `claude mcp add --transport http unreal http://127.0.0.1:8000/mcp`

툴은 `GMNetProfilerToolset` 툴셋에 있습니다(엔진의 툴 검색에서는 `list_toolsets` 에 나옵니다):

| 툴 | 답하는 것 |
|---|---|
| ListCaptures | 측정 목록, 최신순 (역할로 거르기: Server, Client, Game, Editor) |
| GetCaptureSummary | 핵심 숫자와 권장 수정(근거 포함) |
| GetConnectionCosts | 연결별 초당 바이트, 많이 보내는 클래스·오브젝트, 연결마다 가장 많이 보낸 1초 |
| GetBandwidthSpikes | 평소의 두 배를 넘은 초와 그때 보낸 것 |
| GetServerTickBreakdown | 틱 간격 대비 net receive, actor tick, net send; 손실, 핑, 포화 |
| GetServerHiddenWork | 데디케이티드 서버의 애니메이션, 이펙트·사운드 컴포넌트, 이펙트 액터 |
| EstimateServerCost | 입력한 인원·가격으로 계산한 월 송신 트래픽·머신 비용 |
| GetCostSavings | 한 달에 돈이 가장 많이 드는 것: 리플리케이션 클래스, 게임 스레드 스코프, 숨은 작업 |
| CompareCaptures | 지표별 전후 비교, 회귀 판정, 비교 페이지 |
| GetRecordingStatus, StartRecording, StopRecording | 이 에디터에서 녹화 (녹화 전에 도우미가 묻습니다) |

서버 비용 추정에 대해:

- 플레이어가 접속한 상태에서 데디케이티드 서버로 녹화한 측정이 필요합니다. 가격(GB당 송신, 머신 시간당)과 인원은
  도우미가 사용자에게 묻습니다. 플러그인에는 가격이 들어 있지 않습니다.
- 측정이 하나면 리플리케이션 시간을 플레이어당 작업으로, 나머지 틱을 고정 작업으로 봅니다. 인원이 확실히 다른 서버
  측정을 하나 더 녹화하면 고정·플레이어당 부분을 실제로 측정해 나눕니다.
- 수용 인원은 서버 CPU만으로 정합니다(메모리·대역폭 한도는 적용 안 함). 녹화한 PC의 CPU를 서버 CPU로 보고, 머신은
  하루 종일 최대 인원 기준으로 셉니다. 답마다 이 가정과 신뢰도가 함께 나옵니다. 견적이 아니라 추정입니다.

참고:

- 녹화를 빼면 읽기만 합니다: 툴은 `Saved/Profiling/GMNetProfiler` 의 리포트만 읽고 다른 것은 바꾸지 않습니다.
- MCP 서버와 포트는 Unreal 의 Model Context Protocol 플러그인 것이며, 켜고 시작했을 때만 동작합니다. GM Net Profiler
  자체는 포트를 열지 않습니다. 도우미가 보내지 않는 한 리포트는 이 PC 밖으로 나가지 않습니다.
- 5.8 에서는 엔진의 실험 플러그인 **Toolset Registry** 에 의존하므로 에디터가 이를 켭니다(Python Editor Script Plugin,
  Editor Scripting Utilities, File Sandbox 도 함께). 끄려면 `GMNetProfiler.uplugin` 에서 `GMNetProfilerCoreMCP`,
  `GMNetProfilerMCP` 모듈과 `ToolsetRegistry` 항목을 지우세요.
- 에디터 전용, Windows 전용. UE 5.4~5.7 용 플러그인에는 이 툴셋이 없습니다.

## 언어

에디터 메뉴, 프로파일러 창, 알림은 에디터 언어를 따릅니다. 포함된 언어: 영어, 한국어, 일본어, 중국어 간체, 독일어,
프랑스어. 게임 안 오버레이는 게임이 지원하는 언어와 관계없이 리포트와 같은 언어를 씁니다.
`gm.NetProfiler.OverlayLanguage en`(또는 `ko`)으로 고를 수 있습니다. 모든 HTML 리포트는 이 언어들을 한 파일에 담고 있어서,
오른쪽 위 버튼으로 스크립트 없이 바꿔 볼 수 있으며, 쓴 사람의 언어로 열립니다(에디터에서는 에디터 언어, 게임이나
서버에서는 운영체제 언어). CSV 와 JSON 파일은 항상 영어라서 스크립트와 CI 가 어디서나 같은 키를 읽습니다.
플러그인은 게임 자체의 언어 목록에 언어를 추가하지 않습니다.

## 리포트 읽기

공통 구역(판정, 프레임 작업, 끊김, 마커, 채널, 세션 전체)은
[GM Client Profiler](../GMClientProfiler/README.ko.md#리포트-읽기) 와 같습니다.
서버에서 예산은 틱 간격(`NetServerMaxTickRate`, 예: 30 Hz 에서 33.3 ms)이고, 판정은 프레임 **작업** 시간을 쓰므로 다음
틱까지 쉬는 서버를 느리다고 세지 않습니다.

**무엇이 대역폭을 쓰나**(액터, 객체, 프로퍼티별)는 Unreal Insights 의 Networking Insights 가 보여 주는 것입니다.
`-trace=default,net -NetTrace=1 -tracefile` 로 기록하세요. 리포트는 그런 트레이스가 기록 중이었는지 알려 주고 그 파일
이름을 댑니다(끊김과 마커가 그 안에 북마크됨). 프로파일러 자신은 대역폭을 클래스별로 나누지 않습니다. 게임이 도는 동안
엔진이 그것을 싸게 내주지 않고, 추측은 정확하지 않기 때문입니다.

**실행 설정** 은 GM Client Profiler 처럼 수치를 좌우하는 것을 나열합니다. 데디케이티드 서버에서는 프레임 속도 제한과
서버 틱 속도, 그리고 어디서든 프로파일하는 월드의 넷 드라이버에 걸린 **네트워크 에뮬레이션**(`PktLag`,
`PktLagVariance`, `PktJitter`, `PktLoss`, `PktDup`, `PktOrder`, `PktIncomingLagMin/Max`, `PktIncomingLoss`. `NetEmulation.*`
명령이나 `-PktLag=` 같은 옵션으로 정한 것)입니다. 기록 중의 변경은 시간과 프레임과 함께 나열합니다.

**네트워크** 구역에 더해지는 것:

- **트래픽 요약**: 프로파일하는 월드의 평균과 최대(1초 동안) 송신과 수신 KB/s, 양방향 패킷 손실. 플레이 줄만 씁니다
  (다른 수치처럼 맵 로드, 워밍업, 리포트 쓰기 제외).
- **접속 수**: 연결마다, 한도에 얼마나 자주 닿았는지 순으로: 연결된 시간, 송신 KB/s, **한도**(엔진이 그 연결에 허락하는
  속도: 서버의 `MaxClientRate` / `MaxInternetClientRate` 와 클라이언트의 `ConfiguredInternetSpeed` / `ConfiguredLanSpeed`
  중 낮은 쪽. 바뀌었으면 범위), 수신 KB/s, **한도 도달**(대역폭 허용량을 다 써서 엔진이 그 연결에 대한 리플리케이션을
  미룬 틱의 비율), 접속 직후 3초의 한도 도달은 따로 표시(처음 리플리케이션은 보통 잠깐 한도에 닿음), 미뤄진 리플리케이션,
  왕복 시간 평균 / 최대, 손실.
  연결 이름은 `Client 1`, `Client 2`, ...(클라이언트에서는 `Server`)라서 플레이어 주소 없이 리포트를 공유할 수 있습니다.
  `gm.NetProfiler.ShowAddresses 1` 이면 `ip:port` 로 부릅니다.
  한도에 닿은 연결은 게임이 속도 한도보다 많이 보내려 한다는 뜻입니다. 덜 보내거나(관련성, 업데이트 빈도, 휴면, 더 작은
  프로퍼티) 한도를 올리세요.
- **접속 수별 걸린 시간**: 연결된 플레이어 수마다의 월드 틱과 넷 송신, 그리고 연결 하나가 늘 때의 추정 비용(보통 값을
  지나는 직선). 서버가 어떻게 늘어나는지 볼 수 있습니다.

## 채널

| 채널 | 무엇인가 | 엔진 값 |
| --- | --- | --- |
| World tick | 네트워크 월드의 `UWorld::Tick` 전체 | `OnWorldTickStart` -> `OnWorldTickEnd` |
| Net receive | 들어오는 패킷과 RPC(`UNetDriver::TickDispatch`) | `OnWorldTickStart` -> `OnPostTickDispatch` |
| Actor tick | 모든 틱 그룹: 액터, 컴포넌트, 물리 | `OnWorldPreActorTick` -> `OnWorldPostActorTick` |
| Net send | 리플리케이션과 송신(`UNetDriver::TickFlush`) | `OnPreTickFlush` -> `OnPostTickFlush` |
| Sent / Received | 프레임당 바이트, 패킷마다 엔진의 28바이트 IP/UDP 헤더 추정 포함 | `UNetDriver::OutTotalBytes` / `InTotalBytes` |
| Packets sent / received | 프레임당 패킷 | `UNetDriver::OutTotalPackets` / `InTotalPackets` |
| Sent / Received packets lost | 상대가 알려 준 손실 / 감지한 순번 빈틈 | `UNetDriver::OutTotalPacketsLost` / `InTotalPacketsLost` |
| Connections, Saturated connections | 열린 연결, 이번 프레임에 대역폭 허용량에 닿은 연결 | `ClientConnections`, `UNetConnection` 포화 분석 |
| Round trip (avg / worst connection) | 엔진의 연결별 왕복 시간 추정 | `UNetConnection::AvgLag` |
| Frame, Frame (work), Idle | GM Client Profiler 와 같음. 서버에서 Idle 은 다음 틱까지 기다린 시간 | `FApp` |
| Memory (physical / committed), System memory free | 프로세스 워킹 셋과 커밋된 메모리, 여유 물리 메모리. 세션 동안 꾸준한 증가를 알려 줌(메모리 누수 확인, CI 에서는 `-GMNetProfilerMaxMemoryGrowth=`) | 엔진의 프레임별 메모리 스냅샷 |

## 콘솔, 변수, 명령줄

GM Client Profiler 와 같은 구성이며, 콘솔 접두어는 `gm.NetProfiler.`, 플래그 접두어는 `-GMNetProfiler` 입니다:

| | |
| --- | --- |
| 명령 | `Start`, `Stop`, `Report [frames]`, `ExportHtml [path]`, `ExportCsv [path]`, `Marker <text>`, `OpenWindow`, `Experiment [gpu\|cpu\|all]`, `ExperimentCancel` |
| 변수 | `TargetFPS`(서버 기본값: 틱 속도), `HitchMultiplier`(2), `WarmupSeconds`(0), `BufferFrames`(18000), `Overlay`, `MenuKey`(Ctrl+F11), `RecordKey`(Ctrl+Shift+F11), `CornerButton`(-1), `OverlayKey`, `OverlayReportKey`(키 없음), `OverlayScale`, `OverlayLanguage`(리포트와 같음), `CaptureName`(비어 있음), `Insights`(1), `InsightsChannels`, `InsightsExtra`, `InsightsMaxMB`(2048), `InsightsMaxSeconds`(0), `InsightsNamedEvents`(0), `InsightsPartMB`(0), `RecordPIE`, `AutoReportOnExit`(1), `ShowAddresses`(0), `Baseline`(리포트 경로), `MaxRegression`(10) |
| 플래그 | `-GMNetProfiler`, `-GMNetProfilerName=<text>`, `-GMNetProfilerReportAfter=<s>`, `-GMNetProfilerQuit`, `-GMNetProfilerCI`, `-GMNetProfilerMaxOverBudget=<%>`, `-GMNetProfilerMaxHitches=<n>`, `-GMNetProfilerWarmup=<s>`, `-GMNetProfilerInsights[=<channels>\|0]`, `-GMNetProfilerOverlay=<1|2>`, `-GMNetProfilerBaseline=<report>`, `-GMNetProfilerMaxRegression=<%>`, `-GMNetProfilerMaxMemoryGrowth=<MB/min>`, `-GMNetProfilerExperiment=<gpu\|cpu\|all>` |

CI 예(종료 코드 0 = 통과, 1 = 실패, 2 = 리포트를 쓸 수 없었음. JSON 요약에 네트워크 수치가 들어 있음):

```
UnrealEditor.exe MyGame.uproject /Game/Maps/Arena -server -GMNetProfilerReportAfter=600 ^
  -GMNetProfilerQuit -GMNetProfilerCI -GMNetProfilerWarmup=30 -GMNetProfilerMaxOverBudget=1
```

기준 리포트와 비교하기(서버 틱 작업, P99, 1% low, 분당 끊김. 성능 저하는 CI 실패)는
[GM Client Profiler](../GMClientProfiler/README.ko.md#기준과-비교하기) 에 설명한 대로 동작합니다.

## 정확도

한 기계에서 여러 클라이언트로, 각 프로세스에서 프로파일러를 돌려 확인했습니다: 리플리케이트하는 이동 액터가 있는 부하
장면의 데디케이티드 서버(5.8), Lyra 실제 플레이의 패키지 데디케이티드 서버(5.8), 에디터에서 `-server` 로 실행한
데디케이티드 서버(5.6 과 5.8, Lyra), Lyra 실제 플레이의 패키지 리슨 서버(5.6, 런처 엔진):

- 서버가 보냈다고 알린 바이트와 패킷은 클라이언트가 받았다고 알린 것과 같고, 반대 방향도 같습니다. 비교 구간
  가장자리의 프레임 차이 정도(보통 0.5% 미만)입니다. 한 클라이언트를 4000 B/s 로 제한하면 바로 그 연결이 한도 도달과
  제한으로 나옵니다.
- 에디터에서 `-server` 로 실행한 서버는 패키지 서버의 트래픽은 재지만 CPU 비용은 아닙니다: Lyra(5.8, 조종되는 클라이언트 2개,
  같은 맵)에서 초당 바이트와 패킷은 패키지 데디케이티드 서버와 4% 이내였고, 월드 틱과 프레임 작업은 약 1.5배 걸렸습니다
  (에디터 빌드, 쿡하지 않은 콘텐츠. 월드 틱 중앙값 5.5 ms 대 3.6 ms). 대역폭, 리플리케이션, 같은 환경에서의 전후 비교에
  쓰고, 틱 예산은 패키지 서버로 판단하세요. 패키지 리슨 서버는 호스트의 게임도 그리므로 그 프레임은 게임 프레임입니다.
- Linux 패키지 데디케이티드 서버(5.8, WSL 2 의 Ubuntu 26.04, Windows 클라이언트): 클라이언트 하나로 쉬고 있을 때 양방향
  바이트와 패킷이 같았고, 클라이언트 셋의 부하 장면에서는 61초 동안 0.03% 이내로 맞았으며 손실은 없었습니다. 그 트레이스는
  Windows 에디터에서 열려 원인과 액터별 트래픽을 채웠습니다. 기록 중 SIGTERM 이나 Ctrl+C 로 멈추면 종료 코드 0 으로 끝나며
  그때까지 기록한 리포트를 씁니다.
- 패키지 데디케이티드 서버(5.8, Linux 와 Windows, 클라이언트 하나, 트레이스는 Windows 에디터에서 읽음)에 일부러 만든 알려진
  문제: 25 ms 짜리 액터 틱은 틱당 25.0 ms 로 맨 처음에 이름이 나오고, 에뮬레이션한 패킷 손실은 엔진이 센 그대로 보고되며,
  리플리케이트하는 배열이 매 프레임 바뀌는 클래스는 클래스별 트래픽에서 맨 처음에 나오고, 서버에서 아무도 안 보는 일은 알려진
  수(애니메이션되는 메시, 이펙트 액터, 사운드 컴포넌트)로 찾아냅니다.
- 넷 수신 + 액터 틱 + 넷 송신은 월드 틱을 넘지 않고, 월드 틱은 프레임 작업 시간을 넘지 않습니다.
- 받는 쪽이 몇 초 멈추면(소켓 버퍼가 넘침) 엔진이 잃었다고 알린 패킷이 손실 채널에 나옵니다. 손실은 숨기지 않고 알립니다.
- 복제 객체: 리플리케이트하는 배열이 매 프레임 바뀌는 항상 관련된 액터 셋을 이동 액터 150개 옆에 두면, 연결별 내역이
  그 클래스를 맨 처음에 댑니다(모든 연결에서 객체 데이터의 3분의 2). 연결별 바이트는 UDP/IP 헤더 추정 범위 안에서 엔진과 같습니다.

## 한계

- UE 5.8 엔진 문제: Unreal Insights `cpu` 채널을 기록한 패키지 Development 또는 Test 게임, 클라이언트, 서버는 닫을 때
  모든 파일을 쓰고 정상적으로 종료한 뒤에도 종료 코드가 0 이 아니라 777003 이 됩니다(전역 소멸자 단계에서 스레드별 트레이스
  버퍼에 대한 엔진 검사. 엔진 자신의 `-trace=cpu` 도 같음. 5.8.4 에서 확인, 5.6.1 에서는 확인 안 함). 이 프로파일러가
  채널을 켠 경우에는 엔진이 종료된 뒤 프로세스가 자기 코드로 끝납니다: 0, 또는 CI 모드의 `-GMNetProfilerQuit` 에서는
  1 / 2. 다른 누군가가 시작한 트레이스(`-trace=cpu`)는 여전히 777003 으로 끝납니다. 프로파일러는 자기가 트레이스하지 않은
  프로세스(커맨드렛 포함)의 종료는 바꾸지 않습니다.
- 복제 데이터는 객체와 클래스별로 나누며(트레이스의 네트워크 부분), 프로퍼티별로는 나누지 않습니다. 같은 트레이스에서
  Unreal Insights 의 Networking Insights 가 프로퍼티를 보여 줍니다. 액터 하나를 리플리케이트하는 CPU 비용은 넷 드라이버의
  범위와 따로 나누지 않습니다.
- 트레이스는 `InsightsMaxMB`(2048 MB)에서 멈춥니다. 긴 세션의 뒷부분은 나누어 보여 주지 않습니다.
- 트레이스를 읽으려면 그 크기의 약 8~9배의 여유 메모리가 필요합니다. 시작할 때 여유 메모리가 적으면 트레이스를 조각으로
  씁니다(Unreal Insights 참고). 그때 조각조차 읽을 수 없으면 읽지 않고 리포트가 그렇게 알려 줍니다(프로파일러 창에서 다시
  열면 다시 시도).
- 트레이스를 읽는 동안 엔진의 `LogTraceServices` 로그를 끕니다(UE 5.6 은 몇 마이크로초 순서가 어긋난 GPU 타임스탬프를
  오류로 기록하고 스스로 고칩니다. 로그 오류로 실패하는 파이프라인은 매 기록마다 실패할 것입니다). 끝나면 시작 때의
  수준으로 되돌립니다.
- 바이트 수는 패킷 캡처가 아니라 엔진이 센 것이며, 엔진의 IP/UDP 헤더 추정이 포함됩니다.
