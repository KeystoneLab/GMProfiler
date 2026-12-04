# GM Net Profiler

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-Hans.md) · **Deutsch** · [Français](README.fr.md)

> **Hinweis zur Übersetzung:** Diese Seite ist eine Übersetzung des englischen Originals und wurde noch nicht von Muttersprachlern geprüft. Wenn etwas holprig oder falsch klingt, gilt das [englische Original](README.md). Bitte melden Sie es in den [Issues](https://github.com/dgaplove123/GMProfiler/issues), dann korrigieren wir es.

Server-Tick-Kosten und Netzwerkverkehr für Unreal-Engine-Multiplayer-Spiele: der World Tick aufgeteilt in Net Receive, Actor Tick und
Net Send, Bytes und Pakete pro Frame, Paketverlust, Round Trip und welche Verbindungen ihre Bandbreite ausgeschöpft haben. In jedem Frame
auf dem Server (oder Client) aufgezeichnet und als HTML-Bericht geschrieben. Keine Einrichtung, kein Konto, keine zusätzlichen Ports.

![A listen server with two clients, the overlay on the server's window](../images/de/net-overlay.png)
<sub>Szene: Lyra Starter Game, ein Beispielprojekt von Epic Games (nicht enthalten).</sub>

Jeder Wert wird aus den eigenen Zählern der Engine gelesen (`UNetDriver`, `UNetConnection`, World-Tick-Delegates) und wurde geprüft,
indem verglichen wurde, was eine Seite sendete und die andere empfing (siehe [Genauigkeit](#genauigkeit)).

- Engines: Unreal Engine 5.4 bis 5.8, Windows-(Win64-)Server und -Clients. Geprüft auf 5.6.1 und 5.8.4 (unten) sowie auf 5.4, 5.5 und
  5.7 mit Server und Client aus dem Editor. Generische Replikation; keine Abhängigkeit von einem bestimmten Netzwerksystem.
  - Gepackter Dedicated Server (`<Game>Server.exe`): getestet auf 5.8.4.
  - Linux: Nur ein gepackter **Dedicated Server** auf **5.8.4** wurde getestet (Ubuntu 26.04 unter WSL 2, Windows-Clients). Linux-Spiel-
    Clients und Linux-Server auf anderen Engine-Versionen wurden nicht getestet. Ein gepackter Server liest seinen eigenen Trace nicht;
    kopieren Sie den Berichtsordner nach Windows und öffnen Sie den Bericht im Editor (der Bericht sagt das).
  - Auf 5.6.1: Dedicated Server aus den Editor-Binaries (`UnrealEditor <Project>.uproject <Map> -server`) und gepackter Listen Server.
    Ein gepackter Dedicated Server wird dort nicht gebaut: Dafür braucht es eine aus dem Quellcode gebaute Engine (siehe unten).
- Nur ein Entwicklungswerkzeug: aus Shipping-Builds ausgeschlossen. Es öffnet keine Ports und sendet nichts; ein Dedicated Server zeichnet
  lokal auf und schreibt seinen Bericht auf die Festplatte.
- Funktioniert zusammen mit GM Client Profiler (anderes Konsolenpräfix, andere Tastenkürzel und Overlay-Ecke).
- Ab UE 5.8: KI-Assistenten (Claude, Cursor, jeder MCP-Client) können Ihre Aufzeichnungen lesen und Ihre monatlichen Serverkosten schätzen: siehe [KI-Assistenten (MCP, UE 5.8+)](#ki-assistenten-mcp-ue-58).

## Der erste Bericht in fünf Minuten

### Im Editor (Listen Server oder Client, im Editor spielen)

1. Installieren Sie es über Fab, öffnen Sie Ihr Projekt, aktivieren Sie **GM Net Profiler** unter **Bearbeiten > Plugins** und starten Sie
   den Editor neu (oder kopieren Sie den Ordner `GMNetProfiler` in den Ordner `Plugins` Ihres Projekts). Neben **Spielen** erscheint eine
   Schaltfläche **Net**.
2. Klicken Sie auf **Net** (oder **Werkzeuge > GM Net Profiler > Profiler-Fenster öffnen**).

   ![The profiler window](../images/de/net-window.png)

3. Stellen Sie die Spiel-Optionen auf einen Netzwerkmodus (zum Beispiel **Als Listen Server spielen** mit 2 oder mehr Spielern), klicken Sie
   auf **Profiling starten**, dann **Spielen**. Im Einzelprozess-PIE folgt es nur der Server-Welt; sein Overlay (oben rechts) liegt im
   Fenster des Servers.
4. Beenden Sie das Spielen und klicken Sie auf **Stoppen und Bericht schreiben**. Der Bericht erscheint im Fenster: ob der Tick des Servers
   ins Budget passt, was jeder Spieler hinzufügt, wie viel pro Spieler gesendet wird und was zuerst zu tun ist.

   ![The report in the profiler window](../images/de/net-report.png)
   <sub>Szene: Lyra Starter Game (nicht enthalten). Im Editor gemessen; für endgültige Werte einen gepackten Development-Build verwenden.</sub>

### Auf einem Dedicated Server

Fügen Sie der Server-Befehlszeile `-GMNetProfilerReportAfter=300 -GMNetProfilerQuit` hinzu. Er zeichnet fünf Minuten auf, schreibt den
Bericht nach `<Project>/Saved/Profiling/GMNetProfiler/Captures/<Zeit>_..._<Prozess>/` (ein Ordner je Aufnahme, mit ihrem Trace) und beendet sich. Lassen Sie `-Quit` weg, damit der Server weiterläuft;
`-GMNetProfiler` allein zeichnet auf, bis Sie einen Bericht schreiben. Öffnen Sie den Bericht im Profiler-Fenster im Editor (es listet die
Berichte von Servern, die aus demselben Projekt mit `-server` liefen, von Builds in `Saved/StagedBuilds` und von mit
**Gepackten Build hinzufügen...** hinzugefügten Ordnern).

Ein gepackter Dedicated Server ist ein Server-Target, das die Unreal Engine nur mit einer aus dem Quellcode gebauten Engine baut (die
Engine aus dem Epic Games Launcher kann das nicht): Kopieren Sie den Ordner `GMNetProfiler` in den Ordner `Plugins` Ihres Projekts und
packen Sie den Server mit dieser Engine. Ohne eine solche starten Sie den Server aus den Editor-Binaries mit `-server` (gleiche Flags):
Seine Verkehrswerte entsprechen denen eines gepackten Servers, seine CPU-Zeiten sind höher (siehe [Genauigkeit](#genauigkeit)).

### Weitere Wege

**Jede Spielsitzung aufzeichnen** im Profiler-Fenster, **Strg+Umschalt+F11** beim Spielen zum Starten der Aufzeichnung oder zum Stoppen
und Speichern, **Strg+F11** für das Menü im Spiel sowie `gm.NetProfiler.Start` / `gm.NetProfiler.Stop` in der Konsole.
Fährt ein Server normal herunter, während noch nicht berichtete Frames vorliegen, wird zuerst der Bericht geschrieben.
Benennen Sie Aufnahmen mit `-GMNetProfilerName=<Text>` oder `gm.NetProfiler.CaptureName`. Das Profiler-Fenster (Liste mit Map, Länge und
Rucklern, Notizen, Erneut aufnehmen, zwei Berichte vergleichen, ein Zip zum Teilen, Löschen) funktioniert wie bei
[GM Client Profiler](../GMClientProfiler/README.de.md#das-profiler-fenster).

![The network part of a report](../images/de/net-report-network.png)
<sub>Szene: Lyra Starter Game (nicht enthalten).</sub>

## In einem gepackten Spiel

Funktioniert in jeder Konfiguration außer Shipping (Debug, DebugGame, Development, Test). Nichts muss eingerichtet werden:

- Eine **kleine Schaltfläche in einer Ecke** des Spiels zeigt, dass dieser Build gemessen werden kann, ob aufgezeichnet wird und welche
  Taste das Menü öffnet. Sie erscheint nicht beim Spielen im Editor und in Läufen mit `-unattended`. Ein Dedicated Server hat keinen
  Bildschirm: Verwenden Sie seine Befehlszeile (oben).
- **Strg+F11** öffnet das **Menü** (oder klicken Sie auf die Schaltfläche in der Ecke, wenn das Spiel die Maus zeigt): Aufzeichnung
  starten und stoppen, Bericht speichern, Marker setzen, Werte auf dem Bildschirm, Ziel-Bildrate, Unreal Insights, den neuesten Bericht
  oder seinen Ordner öffnen. Klicken Sie oder drücken Sie die Nummer vor einer Zeile; Esc schließt es. Das Spiel läuft weiter; solange
  das Menü offen ist, gehört die Maus ihm, danach wieder dem Spiel.
- **Strg+Umschalt+F11** startet die Aufzeichnung bzw. stoppt sie und speichert den Bericht, ohne Menü.
- **Bei jedem Start dieses Spiels aufzeichnen** im Menü: Danach genügt es, das Spiel zu starten. Normales Schließen speichert den Bericht.
  Was das Menü einstellt, wird in `Options.ini` im Ordner gespeichert, der `Captures/` enthält.
- In der Befehlszeile: `-GMNetProfiler` zeichnet ab dem Start auf, `-GMNetProfilerReportAfter=60 -GMNetProfilerQuit` zeichnet 60 s auf
  und beendet, `-GMNetProfilerMenu` öffnet das Menü, `-GMNetProfilerCornerButton=0` blendet die Schaltfläche aus (`=1` zeigt sie überall).

Die Berichte liegen im eigenen Ordner des gepackten Spiels: `<package>/<Game>/Saved/Profiling/GMNetProfiler/`. Das Profiler-Fenster im
Editor listet die von Builds in `Saved/StagedBuilds` des Projekts; für jeden anderen Ort verwenden Sie dort **Gepackten Build hinzufügen...**.

## Auf einen Blick

Der Anfang jedes Berichts beantwortet vor jeder Tabelle drei Fragen: **Ist es in Ordnung, wo hakt es, und was ist zuerst zu tun**.
Auf einem Dedicated Server spricht er von Ticks und dem Tick-Budget, nicht von Frames und fps.

- **Zustand in einem Wort und einem Satz**: *Reichlich Spielraum*, *Zeitweise darüber* oder *Über dem Budget*, mit der typischen
  Tick-Arbeit gegenüber dem Tick-Budget als Balken („Typische Tick-Arbeit 4.4 ms von 33.3 ms Tick-Budget (30 Hz): 13 %“).
- **Der Weg**: die Fragen, die eine erfahrene Entwicklerin stellt, mit der Antwort dieser Aufnahme hervorgehoben und den nicht gegebenen
  Antworten klein: *Passen die Ticks ins Budget?* &rarr; *Wie viel Spielraum bleibt?* oder *Wie liegen die Ticks darüber?* &rarr;
  *Was zuerst tun?* (ein Link zu diesem Rat).
- **Die wichtigsten Werte**: typische Tick-Arbeit, die langsamsten 1 % der Ticks, der Anteil über dem Budget, Ruckler und aus den eigenen
  Daten des Servers, **was jeder Spieler** zum World Tick **hinzufügt** (mit einer Schätzung, wie viele Spieler ins Budget passen: eine
  Gerade ab der höchsten gemessenen Spielerzahl, nur ab 2 gemessenen Spielern und nur bis zum 4-Fachen des Gemessenen), **Gesendet pro
  Spieler** und **Arbeit, die niemand sieht** (unten). Jeder andere Kennwert ist einen Klick entfernt.

![At a glance](../images/de/net-report-glance.png)
<sub>Szene: Lyra Starter Game (nicht enthalten).</sub>

## Was zuerst zu verbessern ist

Jeder Bericht beginnt mit Ratschlägen, die aus seinen eigenen Werten folgen, die wichtigsten zuerst. Jeder Eintrag nennt die Werte, auf
denen er beruht, und sagt, ob sie **gemessen** oder nur **prüfenswert** sind; wo die Werte es erlauben, sagt er auch, was eine
Verbesserung höchstens bringen kann (etwa welche Einheit die nächste Grenze ist). Ist nichts falsch, sagt er das, mit der verbleibenden
Zeit. Hinweise darunter nennen, was die Werte irreführend machen könnte (im Editor gemessen, kurze Aufnahme, während der Aufnahme
geänderte Einstellungen). Der Rat kann Ihren Code nicht sehen: Ändern Sie eine Sache, nehmen Sie dieselbe Route erneut auf und
vergleichen Sie mit der Baseline. Die JSON-Zusammenfassung enthält dasselbe unter `recommendations` (feste IDs).

## Was die Zeit gekostet hat (aus dem Trace)

Jede Aufnahme zeichnet standardmäßig einen Unreal-Insights-Trace auf, und direkt nach dem Schreiben des Berichts wird der Trace im
Hintergrund gelesen (Sekunden für einige Minuten Spiel). Der Bericht wird dann mit einem Abschnitt **Was die Zeit gekostet hat** neu
geschrieben, mit einer Zeile unter dem passenden Rat („meiste eigene Zeit auf dem Game-Thread: `BP_Enemy_C` 3.2 ms ...“) und unter
jeder Zeile der Ruckler-Tabelle der Kette von Scopes, die die zusätzliche Zeit dieses Rucklers enthielten:

- **Ruckler: wo die zusätzliche Zeit steckte**: für jeden Ruckler beim Spielen der Thread (Game, Render, Task-Threads oder GPU) mit der
  meisten zusätzlichen Arbeit gegenüber einem typischen Frame, dann der innerste Scope, der den Großteil davon enthält. Gruppiert,
  sodass „22 von 22 Rucklern: `UWorld_Tick` &rsaquo; `ConditionalCollectGarbage`“ ins Auge fällt.
- **Wohin die Zeit eines Frames geht**: Game-Thread, Render-Thread, Task-Threads und GPU-Passes als Bäume der größten Scopes, pro Frame
  im Mittel, mit der größten eigenen Zeit. GPU-Pass-Zeiten zählen nur die Zeit, in der die GPU arbeitet (sie ergeben zusammen den
  GPU-Wert des Berichts); Async Compute steht neben der Grafik-Queue.
- **Nach Art der Arbeit**: unter Game-Thread und Task-Threads jeweils ihre eigene Zeit, aufgeteilt in Garbage Collection und Laden,
  Animation, Physik, Bewegung, Netzwerk, KI und Navigation, Effekte und Sound, UI, Blueprint-Skript und Sonstiges, mit den größten Scopes
  jeder Art. Eine grobe Aufteilung nach Scope-Namen (`ABP_...`, `CharacterMovement`, `NetDriver`, `Niagara`...): Ein Scope, der nach
  einer Actor- oder Komponentenklasse benannt ist, zählt als Sonstiges, was auch immer er tut.
- **Die langsamsten GPU-Frames**: was in den langsamsten 5 % der GPU-Frames gegenüber typischen gewachsen ist.
- **Replizierte Objekte pro Verbindung** (Netzwerkteil des Traces): für jede Verbindung, welche Klassen und welche einzelnen Objekte die
  gesendeten Daten füllten (ein Actor zählt mit seinen Komponenten und Unterobjekten) und was die geschäftigste Sekunde füllte. Der Trace
  zählt Paketinhalte; die Byte-Zahlen der Engine im Netzwerk-Abschnitt enthalten zusätzlich den UDP/IP-Header jedes Pakets.

Die Namen sind die eigenen Scope-Namen der Engine: Funktionen, Render-Passes sowie Actor- und Komponenten-Ticks nach Objektname ohne
Nummer (`BP_Enemy_C` für `BP_Enemy_C_3`). Im Editor aktualisiert sich der Bericht von selbst; ein gepacktes Spiel kann keine Traces
lesen, also sagt sein Bericht das, und der Trace wird gelesen, wenn dieser Bericht im Profiler-Fenster des Editors geöffnet wird (mit
seiner `.utrace` daneben). Schalten Sie den Trace aus (`gm.NetProfiler.Insights 0`, `-GMNetProfilerInsights=0` oder das Kontrollkästchen),
wenn nur die Frame-Werte zählen: Er fügt jedem Frame einige Prozent Arbeit hinzu und schreibt einige MB pro Sekunde. Die
JSON-Zusammenfassung enthält dasselbe unter `causes`.

## Serverarbeit, die niemand sieht

Ein Dedicated Server hat keinen Bildschirm und keinen Ton. Was über die üblichen Funktionen gestartet wird, überspringt die Engine dort
bereits: Sounds (`UGameplayStatics`), über ihre Bibliotheken gespawnte Niagara- und Cascade-Systeme, Niagara-Aktivierung,
Cascade-Updates, Cloth, Widget-Komponenten und Skeletal-Mesh-Physik (jeweils, sofern keine Einstellung es wieder einschaltet). Was
trotzdem läuft und was der Abschnitt **Serverarbeit, die niemand sieht** (nur Dedicated-Server-Welten) zeigt:

- **Animation**: Skeletal Meshes, deren Animation der Server getickt hat, exakt direkt nach dem Actor Tick gezählt (`PoseTickedThisFrame`),
  nach Actor-Klasse und Komponente, mit ihrer `Visibility Based Anim Tick Option`: `AlwaysTickPoseAndRefreshBones` animiert und berechnet
  jeden Tick alle Bones, `AlwaysTickPose` (der Standard jedes `ACharacter`) animiert jeden Tick, `OnlyTickMontages...` nur während eine
  Montage läuft, `OnlyTickPoseWhenRendered` nie auf einem Server. Gemessen in Lyra 5.8 (gepackter Dedicated Server, L_Expanse): Animation
  kostete etwa 1.2 ms des Game-Threads des Servers pro Tick, etwa 28 % seiner Arbeit. Behalten Sie sie dort, wo der Server die Pose braucht
  (Treffertests gegen Bones, Gameplay-Sockets, Root Motion aus dem Animationsgraphen, Notifies, die Gameplay steuern).
- **Effekt- und Sound-Komponenten** (Niagara, Cascade, Audio, Decals, Widgets) in der Server-Welt: wie viele existierten und tickten,
  auf dem Server aktualisierte Cascade-Systeme (`bUpdateOnDedicatedServer`) und wie viele während der Aufzeichnung **erstellt** wurden, nach
  besitzender Actor-Klasse: Die Engine verwirft, was sie zeigen oder abspielen würden, aber ihre Erstellung und die Logik darum herum
  kosten trotzdem. Ein Multicast-RPC läuft auch auf dem Server.
- **Auf dem Server gespawnte Actors**, nach Klasse; eine Klasse, die nicht repliziert, aber Effekt- oder Sound-Komponenten trägt, wird
  markiert (wahrscheinlich ein Effekt, den nur Clients brauchen).
- **Assets im Speicher des Servers**, wenn der Bericht geschrieben wird: Sounds, Texturen, Niagara- und Cascade-Systeme, Anzahl und Größe.
  Ein gepackter Server ohne Grafik oder Audio lädt deren Daten nicht, daher ist ihre Größe meist nahe 0; im Editor sind die eigenen
  Assets des Editors enthalten.

Jeder Befund wird zu einem Rat (*prüfenswert*) mit dem, was zu ändern ist und wann man es behält; mit einem Trace sagt der Rat auch, wie
viel Zeit diese Art von Arbeit pro Tick gekostet hat. Der Rundgang läuft alle 2 s direkt nach dem Actor Tick des Servers und misst sich
selbst (etwa 0.05 ms pro Durchgang in den Tests); Effekt-Komponenten werden von einem Objekterstellungs-Listener gezählt, der nur während
einer Aufnahme installiert ist. Die JSON-Zusammenfassung enthält dasselbe unter `serverWork`.

## Prüfen, was hier die Zeit kostet

**Prüfen, was hier die Zeit kostet** im Profiler-Fenster (beim Spielen; oder `gm.NetProfiler.Experiment` in der Konsole eines Spiels)
misst, indem es an Ihrem Standort eine Sache nach der anderen ausschaltet:

- **GPU**, mit pausiertem Spiel, damit das Bild gleich bleibt: halbe Auflösung, dynamische Schatten, Lumen Global Illumination und
  Reflexionen (wenn verwendet), Transluzenz, Post-Processing, Nebel, Wolken, Himmelsatmosphäre, Partikel, Skeletal Meshes, Static Meshes,
  Landschaft, Foliage, Ambient Occlusion, Decals, Screen Space Reflections.
- **Game-Thread**, mit laufendem Spiel: die Ticks der häufigsten tickenden Actor-Klassen (vom Spieler gesteuerte Pawns, Controller und
  Game-Framework-Actors bleiben an), dann der häufigsten Komponentenklassen.

Jeder Schalter wird zwischen zwei Zeiträumen gemessen, in denen alles an ist; die Änderung ist die Differenz zu ihrem Mittel, und wie
stark sich diese beiden unterschieden, wird als Rauschen gezeigt. Nach jedem wird alles zurückgesetzt (insgesamt etwa eine Minute). Das
Ergebnis ist eine Seite in der Berichtsliste. Ausschalten zeigt, was etwas hier kostet, nicht wie man es billiger macht, und Kosten
überlappen sich. Nicht während der Aufzeichnung (es würde sich mit ihr vermischen). Aus der Befehlszeile:
`-GMNetProfilerExperiment=gpu|cpu|all` (`-GMNetProfilerExperimentAfter=<s>`, Standard 10, und `-GMNetProfilerQuit`, um nach dem Schreiben
der Seite zu beenden).

## Unreal Insights

**Trace für Unreal Insights aufzeichnen** im Profiler-Fenster ist standardmäßig an, mit dem Channel `net` (`-GMNetProfilerInsights` oder
`=<Channels>` in der Befehlszeile eines gepackten Builds oder Servers): Ein Trace startet und stoppt mit jeder Aufnahme, und der Bericht
liest ihn (siehe oben). Die `.utrace`-Datei wird neben den Bericht geschrieben, der Bericht nennt sie, und jeder Ruckler und jeder Marker
ist darin ein Lesezeichen. **In Unreal Insights öffnen** öffnet den Trace des angezeigten Berichts.

- **Was**: Kontrollkästchen für die üblichen Channels, Schnellauswahl (Leicht, Normal, Laden, Rendering, Netzwerk), jeder andere Channel
  des Prozesses unter **Andere Channels** und eine freie Liste eigener Einträge (Channels oder Presets, wie bei `-trace=`). Namen, die
  nicht aufgezeichnet werden können, werden direkt dort aufgeführt. Als „nur beim Start“ markierte Channels (Speicherzuweisungen)
  brauchen stattdessen `-trace=` in der Befehlszeile.
- **Wie viel**: größte Datei (Standard 2048 MB) und längste Zeit. Am Limit stoppt nur der Trace; die Aufnahme läuft weiter.
- **Teile**: Das Lesen eines Traces braucht etwa 9 MB Speicher pro MB Trace. Konnte der freie Speicher beim Start keinen Trace in Größe
  des Limits lesen, wird der Trace in Teilen geschrieben (`trace.utrace`, `trace.part2.utrace`, ...), jeder klein genug zum Lesen, und
  der Bericht liest sie nacheinander (gemessen: ein 682-MB-Trace in 128-MB-Teilen wurde mit etwa 1.3 GB Speicher gelesen; seine Werte
  stimmen mit einer Ein-Datei-Aufnahme derselben Szene überein). Mit genug Speicher bleibt es eine Datei. **Trace bei wenig Arbeitsspeicher
  aufteilen** im Profiler-Fenster (standardmäßig an) oder `gm.NetProfiler.InsightsPartMB` (0 = so, -1 = immer eine Datei, N = Teile von
  N MB). Der Moment zwischen zwei Teilen (ein oder zwei Frames) fehlt im Trace; In Unreal Insights öffnen öffnet den ersten Teil.
- Genau die gewählten Channels werden aufgezeichnet; ihr vorheriger Zustand wird danach wiederhergestellt.
- Einen Trace, den schon jemand anderes aufzeichnet (der von GM Client Profiler, die Trace-Schaltfläche des Editors, `-trace=` in der
  Befehlszeile), wird nie gestoppt oder neu gestartet. Die Aufnahme verwendet ihn stattdessen: Ruckler werden darin als Lesezeichen
  gesetzt, Channels, die diese Aufnahme braucht und die er nicht aufzeichnet (`net`), werden für die Aufnahme eingeschaltet (danach wieder
  aus), und der Bericht liest seine Frames und Bytes pro Actor-Klasse aus der Datei (oder den Dateien) dieses Traces. Der Bericht nennt
  diese Datei; sie wird mit dem Bericht nicht gelöscht. Ein Trace, der an einen Trace-Server statt in eine Datei geht, kann danach nicht
  gelesen werden.
- Ein Bericht, der geschrieben wird, während die Aufnahme weiterläuft (`-GMNetProfilerReportAfter` ohne `-GMNetProfilerQuit`, wie auf einem
  weiterlaufenden Server), liest seinen Trace, wenn die Aufnahme stoppt (`gm.NetProfiler.Stop`); Lesen kostet Speicher und einen CPU-Kern,
  was sich in den noch aufgezeichneten Frames zeigen würde. Wird der Server vorher geschlossen, liest ihn das Öffnen des Berichts im
  Profiler-Fenster.
- Tracing kostet in jedem Frame etwas. Die Einstellungen des Laufs im Bericht sagen, ob es an war, damit Läufe mit und ohne nicht
  versehentlich verglichen werden; der Frame, in dem der Trace startete, bleibt aus den Werten heraus.
- **Als Startoptionen kopieren** kopiert die Befehlszeile, die in einem gepackten Development-Build oder Server genauso aufzeichnet.

## KI-Assistenten (MCP, UE 5.8+)

Ab Unreal Engine 5.8 gibt das Plugin KI-Assistenten (Claude, Cursor, VS Code Copilot oder jedem MCP-Client) über den
Model-Context-Protocol-Server der Engine Lesezugriff auf Ihre Aufzeichnungen. Fragen Sie in normalen Worten, zum Beispiel
„Was kosten mich 2.000 Spieler im Monat?“, „Welche replizierte Klasse sendet jedem Spieler am meisten?“ oder „Hat meine
Änderung die Bytes pro Verbindung gesenkt?“; der Assistent ruft die Werkzeuge unten auf und antwortet aus Ihren Aufzeichnungen.

Einmal einrichten:

1. **Model Context Protocol** aktivieren (Bearbeiten > Plugins, Experimental) und den Editor neu starten.
2. Seinen Server starten: Projekteinstellungen > Plugins > Model Context Protocol > **Auto Start Server**, oder den Editor
   mit `-ModelContextProtocolStartServer` starten. Er lauscht auf `http://127.0.0.1:8000/mcp` (nur lokale Verbindungen).
3. Den Assistenten mit dieser Adresse verbinden. Claude Code: `claude mcp add --transport http unreal http://127.0.0.1:8000/mcp`

Die Werkzeuge liegen im Toolset `GMNetProfilerToolset` (die Werkzeugsuche der Engine listet es unter `list_toolsets`):

| Werkzeug | Beantwortet |
|---|---|
| ListCaptures | Aufzeichnungen, neueste zuerst (Filter nach Rolle: Server, Client, Game, Editor) |
| GetCaptureSummary | Kennzahlen und die empfohlenen Korrekturen mit ihren Belegen |
| GetConnectionCosts | Bytes pro Sekunde je Verbindung, die meistsendenden replizierten Klassen und Objekte, die Spitzensekunde jeder Verbindung |
| GetBandwidthSpikes | Sekunden über dem Doppelten des üblichen Verkehrs und was ihn gesendet hat |
| GetServerTickBreakdown | Net Receive, Actor Tick, Net Send gegenüber dem Tick-Intervall; Verlust, Ping, Sättigung |
| GetServerHiddenWork | Animation, Effekt- und Sound-Komponenten und Effekt-Actors auf einem Dedicated Server |
| EstimateServerCost | Monatliche Egress- und Maschinenkosten für Ihre Spielerzahlen und Preise |
| GetCostSavings | Was im Monat am meisten Geld kostet: replizierte Klassen, Game-Thread-Scopes, unsichtbare Arbeit |
| CompareCaptures | Vorher/nachher je Metrik, Regressionsurteil, Vergleichsseite |
| GetRecordingStatus, StartRecording, StopRecording | In diesem Editor aufzeichnen (der Assistent fragt vor dem Aufzeichnen) |

Zur Schätzung der Serverkosten:

- Sie braucht eine Aufzeichnung auf dem Dedicated Server mit verbundenen Spielern. Der Assistent fragt Sie nach Ihren Preisen
  (Egress pro GB, Maschine pro Stunde) und Spielerzahlen: Das Plugin enthält keine Preise.
- Mit einer Aufzeichnung gilt die Replikationszeit als Arbeit pro Spieler und der Rest des Ticks als fest. Zeichnen Sie eine
  zweite Serveraufzeichnung mit deutlich anderer Spielerzahl auf, werden fester und spielerabhängiger Anteil stattdessen gemessen.
- Die Kapazität wird nur durch die Server-CPU begrenzt (Speicher- und Bandbreitengrenzen werden nicht angewendet), die CPU des
  aufzeichnenden Rechners gilt als die des Servers, und Maschinen werden den ganzen Tag für die Spitzenzahl gezählt. Jede Antwort
  nennt diese Annahmen und eine Zuverlässigkeit. Es ist eine Schätzung, kein Angebot.

Hinweise:

- Bis auf das Aufzeichnen nur lesend: Die Werkzeuge lesen die Berichte in `Saved/Profiling/GMNetProfiler` und ändern
  sonst nichts.
- Der MCP-Server und sein Port gehören zum Model-Context-Protocol-Plugin von Unreal und laufen nur, wenn Sie es aktivieren
  und starten; GM Net Profiler selbst öffnet keinen Port. Berichte verlassen Ihren Rechner nur, wenn Ihr Assistent sie sendet.
- Unter 5.8 hängt das Plugin vom experimentellen Engine-Plugin **Toolset Registry** ab, das der Editor dann aktiviert (mit
  Python Editor Script Plugin, Editor Scripting Utilities und File Sandbox). Um sie ausgeschaltet zu lassen, entfernen Sie
  die Module `GMNetProfilerCoreMCP` und `GMNetProfilerMCP` sowie den Eintrag `ToolsetRegistry` aus `GMNetProfiler.uplugin`.
- Nur Editor, nur Windows. Die Versionen des Plugins für UE 5.4 bis 5.7 enthalten das Toolset nicht.

## Sprachen

Die Editor-Menüs, das Profiler-Fenster und Benachrichtigungen folgen der Sprache des Editors. Enthalten: Englisch, Koreanisch, Japanisch,
vereinfachtes Chinesisch, Deutsch und Französisch. Das Overlay im Spiel verwendet dieselbe Sprache wie die Berichte, egal welche Sprachen
Ihr Spiel hat; `gm.NetProfiler.OverlayLanguage en` (oder `ko`) wählt eine. Jeder HTML-Bericht enthält alle diese Sprachen in einer Datei:
Die Schaltflächen oben rechts wechseln ohne Skript zwischen ihnen, und der Bericht öffnet in der Sprache dessen, der ihn geschrieben hat
(im Editor die Sprache des Editors, in einem Spiel oder Server die des Betriebssystems). CSV- und JSON-Dateien sind immer Englisch, damit
Skripte und CI überall dieselben Schlüssel lesen. Das Plugin fügt der Sprachliste Ihres Spiels nie eine Sprache hinzu.

## Den Bericht lesen

Die gemeinsamen Abschnitte (Urteil, Frame-Arbeit, Ruckler, Marker, Kanäle, Gesamte Sitzung) funktionieren wie bei
[GM Client Profiler](../GMClientProfiler/README.de.md#den-bericht-lesen).
Auf einem Server ist das Budget sein Tick-Intervall (`NetServerMaxTickRate`, z. B. 33.3 ms bei 30 Hz), und das Urteil verwendet die
Frame-**Arbeits**zeit, sodass ein Server, der bis zu seinem nächsten Tick ruht, nicht als langsam zählt.

**Was die Bandbreite verbraucht** (pro Actor, Objekt, Property) zeigt das Networking Insights von Unreal Insights: Zeichnen Sie mit
`-trace=default,net -NetTrace=1 -tracefile` auf. Der Bericht sagt, ob ein solcher Trace aufgezeichnet wurde, und nennt die Datei (Ruckler
und Marker sind darin als Lesezeichen gesetzt). Der Profiler selbst schlüsselt die Bandbreite nicht nach Klasse auf: Die Engine stellt das
während des Spiels nicht günstig bereit, und eine Schätzung wäre nicht genau.

**Einstellungen des Laufs** listen wie bei GM Client Profiler auf, was die Werte prägt. Auf einem Dedicated Server sind das das
Bildraten-Limit und die Server-Tick-Rate; überall die auf dem Net Driver der profilierten Welt wirksame **Netzwerkemulation** (`PktLag`,
`PktLagVariance`, `PktJitter`, `PktLoss`, `PktDup`, `PktOrder`, `PktIncomingLagMin/Max`, `PktIncomingLoss`, wie durch `NetEmulation.*`-
Befehle oder Optionen wie `-PktLag=` gesetzt). Eine Änderung während der Aufnahme wird mit Zeit und Frame aufgeführt.

Der Abschnitt **Netzwerk** ergänzt:

- **Verkehrsübersicht**: mittlere und Spitzen-(über 1 s) Sende- und Empfangsrate in KB/s für die profilierte Welt sowie Paketverlust in
  beide Richtungen, über Spielzeilen (Map-Ladevorgänge, Aufwärmen und Berichtsschreiben ausgenommen, wie bei den anderen Werten).
- **Verbindungen**: pro Verbindung, sortiert danach, wie oft sie ausgelastet war: verbundene Zeit, gesendete KB/s, ihr **Limit** (die Rate,
  die die Engine ihr erlaubt: das niedrigere von `MaxClientRate` / `MaxInternetClientRate` des Servers und `ConfiguredInternetSpeed` /
  `ConfiguredLanSpeed` des Clients; ein Bereich, wenn es sich änderte), empfangene KB/s, **Ausgelastet** (Anteil ihrer Ticks, in denen sie
  ihr Bandbreitenkontingent aufgebraucht hatte, sodass die Engine die Replikation an sie zurückhielt), Auslastung in den ersten 3 s nach
  dem Beitritt getrennt gezeigt (die erste Replikation erreicht normalerweise kurz das Limit), zurückgehaltene Replikationen, Round Trip
  Mittel / Maximum, Verlust.
  Verbindungen heißen `Client 1`, `Client 2`, ... (`Server` auf einem Client), sodass Berichte ohne Spieleradressen geteilt werden können;
  `gm.NetProfiler.ShowAddresses 1` benennt sie stattdessen nach `ip:port`.
  Eine ausgelastete Verbindung bedeutet, dass das Spiel mehr sendet, als das Ratenlimit erlaubt: Senden Sie weniger (Relevanz,
  Aktualisierungsfrequenz, Dormancy, kleinere Properties) oder erhöhen Sie die Limits.
- **Kosten nach Anzahl der Verbindungen**: World Tick und Net Send bei jeder Zahl verbundener Spieler sowie die geschätzten Kosten jeder
  zusätzlichen Verbindung (eine Gerade durch die typischen Werte), um zu sehen, wie der Server skaliert.

## Kanäle

| Channel | Was es ist | Engine-Quelle |
| --- | --- | --- |
| World tick | Alles in `UWorld::Tick` der vernetzten Welt | `OnWorldTickStart` -> `OnWorldTickEnd` |
| Net receive | Eingehende Pakete und RPCs (`UNetDriver::TickDispatch`) | `OnWorldTickStart` -> `OnPostTickDispatch` |
| Actor tick | Alle Tick-Gruppen: Actors, Komponenten, Physik | `OnWorldPreActorTick` -> `OnWorldPostActorTick` |
| Net send | Replikation und Senden (`UNetDriver::TickFlush`) | `OnPreTickFlush` -> `OnPostTickFlush` |
| Sent / Received | Bytes pro Frame, einschließlich der 28-Byte-IP/UDP-Header-Schätzung der Engine pro Paket | `UNetDriver::OutTotalBytes` / `InTotalBytes` |
| Packets sent / received | Pakete pro Frame | `UNetDriver::OutTotalPackets` / `InTotalPackets` |
| Sent / Received packets lost | Von der Gegenseite gemeldeter Verlust / erkannte Sequenzlücken | `UNetDriver::OutTotalPacketsLost` / `InTotalPacketsLost` |
| Connections, Saturated connections | Offene Verbindungen; die, die in diesem Frame ihr Bandbreitenkontingent erreichten | `ClientConnections`, Auslastungsanalyse von `UNetConnection` |
| Round trip (avg / worst connection) | Round-Trip-Schätzung der Engine pro Verbindung | `UNetConnection::AvgLag` |
| Frame, Frame (work), Idle | Wie bei GM Client Profiler; auf einem Server ist Idle das Warten auf den nächsten Tick | `FApp` |
| Memory (physical / committed), System memory free | Working Set und Committed Memory des Prozesses, freier physischer Speicher; stetiges Wachstum über die Sitzung wird gemeldet (Speicherleck-Prüfung, `-GMNetProfilerMaxMemoryGrowth=` in CI) | Der Speicher-Snapshot der Engine pro Frame |

## Konsole, Variablen und Befehlszeile

Derselbe Satz wie bei GM Client Profiler mit dem Konsolenpräfix `gm.NetProfiler.` und dem Flag-Präfix `-GMNetProfiler`:

| | |
| --- | --- |
| Befehle | `Start`, `Stop`, `Report [frames]`, `ExportHtml [path]`, `ExportCsv [path]`, `Marker <text>`, `OpenWindow`, `Experiment [gpu\|cpu\|all]`, `ExperimentCancel` |
| Variablen | `TargetFPS` (Server-Standard: seine Tick-Rate), `HitchMultiplier` (2), `WarmupSeconds` (0), `BufferFrames` (18000), `Overlay`, `MenuKey` (Ctrl+F11), `RecordKey` (Ctrl+Shift+F11), `CornerButton` (-1), `OverlayKey`, `OverlayReportKey` (keine Taste), `OverlayScale`, `OverlayLanguage` (wie die Berichte), `CaptureName` (leer), `Insights` (1), `InsightsChannels`, `InsightsExtra`, `InsightsMaxMB` (2048), `InsightsMaxSeconds` (0), `InsightsNamedEvents` (0), `InsightsPartMB` (0), `RecordPIE`, `AutoReportOnExit` (1), `ShowAddresses` (0), `Baseline` (Berichtspfad), `MaxRegression` (10) |
| Flags | `-GMNetProfiler`, `-GMNetProfilerName=<text>`, `-GMNetProfilerReportAfter=<s>`, `-GMNetProfilerQuit`, `-GMNetProfilerCI`, `-GMNetProfilerMaxOverBudget=<%>`, `-GMNetProfilerMaxHitches=<n>`, `-GMNetProfilerWarmup=<s>`, `-GMNetProfilerInsights[=<channels>\|0]`, `-GMNetProfilerOverlay=<1|2>`, `-GMNetProfilerBaseline=<report>`, `-GMNetProfilerMaxRegression=<%>`, `-GMNetProfilerMaxMemoryGrowth=<MB/min>`, `-GMNetProfilerExperiment=<gpu\|cpu\|all>` |

CI-Beispiel (Exit-Code 0 = bestanden, 1 = nicht bestanden, 2 = ein Bericht konnte nicht geschrieben werden; die JSON-Zusammenfassung
enthält die Netzwerkwerte):

```
UnrealEditor.exe MyGame.uproject /Game/Maps/Arena -server -GMNetProfilerReportAfter=600 ^
  -GMNetProfilerQuit -GMNetProfilerCI -GMNetProfilerWarmup=30 -GMNetProfilerMaxOverBudget=1
```

Der Vergleich mit einem Baseline-Bericht (Server-Tick-Arbeit, P99, 1% low, Ruckler pro Minute; eine Verschlechterung lässt CI scheitern)
funktioniert wie bei [GM Client Profiler](../GMClientProfiler/README.de.md#vergleich-mit-einer-baseline) beschrieben.

## Genauigkeit

Geprüft mit mehreren Clients auf einem Rechner, wobei jeder Prozess den Profiler ausführte: ein Dedicated Server auf einer Stressszene mit
replizierten Movern (5.8), ein gepackter Dedicated Server bei echtem Spiel in Lyra (5.8), ein Dedicated Server aus dem Editor mit `-server`
(5.6 und 5.8, Lyra) und ein gepackter Listen Server bei echtem Spiel in Lyra (5.6, Launcher-Engine):

- Bytes und Pakete, die der Server als gesendet meldet, entsprechen dem, was die Clients als empfangen melden, und umgekehrt, innerhalb der
  Frames an den Rändern des verglichenen Fensters (typischerweise unter 0.5 %). Mit einem auf 4000 B/s begrenzten Client wird genau diese
  Verbindung als ausgelastet und begrenzt gemeldet.
- Ein Server aus dem Editor mit `-server` misst den Verkehr eines gepackten Servers, nicht seine CPU-Kosten: In Lyra (5.8, zwei gesteuerte
  Clients, gleiche Map) lagen seine Bytes und Pakete pro Sekunde innerhalb von 4 % eines gepackten Dedicated Servers, während World Tick und
  Frame-Arbeit etwa 1.5-mal so lange dauerten (Editor-Build, ungecookter Inhalt; World Tick Median 5.5 ms gegenüber 3.6 ms). Verwenden Sie
  ihn für Bandbreite, Replikation und Vorher-Nachher-Vergleiche im selben Aufbau; beurteilen Sie das Tick-Budget auf einem gepackten Server.
  Ein gepackter Listen Server rendert auch das Spiel des Hosts, daher ist sein Frame ein Spiel-Frame.
- Linux-Dedicated-Server gepackt (5.8, Ubuntu 26.04 unter WSL 2, Windows-Clients): Im Leerlauf mit einem Client waren Bytes und Pakete in
  beide Richtungen gleich; auf der Stressszene mit drei Clients stimmten sie über 61 s innerhalb von 0.03 % überein, ohne Verlust. Sein
  Trace ließ sich im Windows-Editor öffnen und füllte die Ursachen und den Verkehr pro Actor. Mit SIGTERM oder Strg+C während der Aufzeichnung
  gestoppt, endet er mit Exit-Code 0 und schreibt den Bericht über das bis dahin Aufgezeichnete.
- Absichtlich erzeugte bekannte Probleme auf gepackten Dedicated Servern (5.8, Linux und Windows, ein Client, Trace im Windows-Editor
  gelesen): ein Actor-Tick von 25 ms wird mit 25.0 ms pro Tick zuerst genannt; emulierter Paketverlust wird so gemeldet, wie die Engine ihn
  zählte; eine Klasse, deren repliziertes Array sich jeden Frame ändert, wird im Verkehr pro Klasse zuerst genannt; Arbeit, die auf einem
  Server niemand sieht, wird mit ihren bekannten Zahlen gefunden (animierte Meshes, Effekt-Actors, Sound-Komponenten).
- Net Receive + Actor Tick + Net Send überschreiten nie den World Tick, und der World Tick überschreitet nie die Frame-Arbeitszeit.
- Wenn ein Empfänger für Sekunden hängt (sein Socket-Puffer läuft über), erscheinen die Pakete, die die Engine als verloren meldet, in den
  Verlust-Channels: Verlust wird gemeldet, nicht versteckt.
- Replizierte Objekte: Mit drei immer relevanten Actors, deren repliziertes Array sich jeden Frame ändert, neben 150 bewegten Actors nennt
  die Aufschlüsselung pro Verbindung diese Klasse zuerst (zwei Drittel der Objektdaten auf jeder Verbindung); die Bytes pro Verbindung
  entsprechen denen der Engine innerhalb ihrer UDP/IP-Header-Schätzung.

## Grenzen

- Problem der UE-5.8-Engine: Ein gepacktes Development- oder Test-Spiel, ein Client oder Server, der den Unreal-Insights-Channel `cpu`
  aufgezeichnet hat, endet beim Schließen mit Exit-Code 777003 statt 0, nach einem normalen Herunterfahren mit allen geschriebenen Dateien
  (eine Engine-Prüfung der Trace-Puffer pro Thread während der globalen Destruktoren; das eigene `-trace=cpu` der Engine tut dasselbe;
  geprüft auf 5.8.4, nicht auf 5.6.1). Hat dieser Profiler den Channel eingeschaltet, endet der Prozess stattdessen nach dem Herunterfahren
  der Engine mit seinem eigenen Code: 0, oder mit `-GMNetProfilerQuit` im CI-Modus 1 / 2. Ein von jemand anderem gestarteter Trace
  (`-trace=cpu`) endet weiterhin mit 777003; der Profiler ändert das Ende von Prozessen nicht, die er nicht getract hat (auch nicht von Commandlets).
- Replizierte Daten werden pro Objekt und Klasse aufgeschlüsselt (aus dem Netzwerkteil des Traces), nicht pro Property; Networking Insights
  von Unreal Insights zeigt Properties für denselben Trace. Die CPU-Kosten der Replikation eines einzelnen Actors werden nicht vom Scope des
  Net Drivers getrennt.
- Ein Trace stoppt bei `InsightsMaxMB` (2048 MB): Spätere Teile einer langen Sitzung werden nicht aufgeschlüsselt.
- Das Lesen eines Traces braucht freien Speicher von etwa dem 8- bis 9-Fachen seiner Größe; mit weniger freiem Speicher beim Start wird der
  Trace in Teilen geschrieben (siehe Unreal Insights), und wenn dann nicht einmal ein Teil gelesen werden kann, wird er nicht gelesen, und
  der Bericht sagt das (erneutes Öffnen im Profiler-Fenster versucht es noch einmal).
- Während ein Trace gelesen wird, ist das `LogTraceServices`-Log der Engine stummgeschaltet (UE 5.6 protokolliert um wenige Mikrosekunden
  vertauschte GPU-Zeitstempel als Fehler und korrigiert sie selbst; eine Pipeline, die bei Log-Fehlern scheitert, würde bei jeder Aufnahme
  scheitern). Danach wird es auf seine Startstufe zurückgesetzt.
- Byte-Zahlen sind das, was die Engine zählt, einschließlich ihrer IP/UDP-Header-Schätzung, kein Paketmitschnitt.
