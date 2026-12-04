# GM Client Profiler

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-Hans.md) · **Deutsch** · [Français](README.fr.md)

> **Hinweis zur Übersetzung:** Diese Seite ist eine Übersetzung des englischen Originals und wurde noch nicht von Muttersprachlern geprüft. Wenn etwas holprig oder falsch klingt, gilt das [englische Original](README.md). Bitte melden Sie es in den [Issues](https://github.com/dgaplove123/GMProfiler/issues), dann korrigieren wir es.

Frame-Zeit, Game- / Render- / RHI-Thread, GPU, Draw Calls, Speicher, Laden und Ruckler für Unreal-Engine-Spiele,
in jedem Frame aufgezeichnet und als HTML-Bericht geschrieben, den Sie im Browser oder direkt im Editor lesen.
Der Bericht sagt in einfachen Worten, ob das Spiel in Ordnung ist, wo es hakt und was zuerst zu tun ist.
Keine Einrichtung, kein Konto, kein Netzwerk.

![The overlay while playing](../images/de/client-overlay.png)
<sub>Szene: Lyra Starter Game, ein Beispielprojekt von Epic Games (nicht enthalten).</sub>

Jeder Wert wird aus derselben Engine-Quelle gelesen, die `stat unit` und der CSV-Profiler der Engine verwenden, und wurde
Frame für Frame mit ihnen abgeglichen (siehe [Genauigkeit](#genauigkeit)).

- Engines: Unreal Engine 5.4 bis 5.8, Windows (Win64). Mit der Engine abgeglichen auf 5.6.1 und 5.8.4 im Editor, mit `-game`
  und in gepackten Spielen, auf 5.4, 5.5 und 5.7 im Editor und mit `-game`. Grafik: DirectX 12, DirectX 11 und Vulkan
  (was DirectX 11 und 5.4 / 5.5 nicht verraten, steht unter [Grenzen](#grenzen)).
  Unter Linux wird kein Code gebaut: Ein Linux Dedicated Server eines Projekts, in dem das Plugin aktiviert ist, wird trotzdem gebaut
  und läuft (getestet auf 5.8.4 mit GM Net Profiler, der Server misst).
- Nur ein Entwicklungswerkzeug: Das Plugin ist aus Shipping-Builds ausgeschlossen. Es öffnet keine Netzwerk-Ports und sendet nichts.
- Funktioniert zusammen mit GM Net Profiler (anderes Konsolenpräfix, andere Tastenkürzel und Overlay-Ecke).
- Ab UE 5.8: KI-Assistenten (Claude, Cursor, jeder MCP-Client) können Ihre Aufzeichnungen lesen und eine starten: siehe [KI-Assistenten (MCP, UE 5.8+)](#ki-assistenten-mcp-ue-58).

## Der erste Bericht in fünf Minuten

### 1. Aktivieren

Installieren Sie es über Fab, öffnen Sie Ihr Projekt, aktivieren Sie **GM Client Profiler** unter **Bearbeiten > Plugins** und starten
Sie den Editor neu (oder kopieren Sie den Ordner `GMClientProfiler` in den Ordner `Plugins` Ihres Projekts). Neben **Spielen** erscheint
eine Schaltfläche **Client**.

![The Client button next to Play](../images/de/client-toolbar.png)

### 2. Das Profiler-Fenster öffnen

Klicken Sie auf **Client** (oder **Werkzeuge > GM Client Profiler > Profiler-Fenster öffnen**). Es öffnet sich als Tab neben dem
Level-Editor: links die Optionen, darunter die Liste der Berichte, rechts der Bericht.

![The profiler window](../images/de/client-window.png)

### 3. Beim Spielen aufzeichnen

Klicken Sie auf **Profiling starten**, dann auf **Spielen**, und spielen Sie den Teil, den Sie messen möchten. Während der Aufzeichnung
zeigt die Schaltfläche **REC** und die Zeit, und das Fenster zeigt Live-Werte der letzten Frames.

![Recording](../images/de/client-recording.png)

Wählen Sie unter *Overlay in der Spielansicht* **Kompakt** oder **Detailliert**, um die Werte direkt im Spiel zu sehen: die Frame-Zeit
gegenüber dem Budget, ob sie darin liegt, und was den Frame begrenzt (GPU, Game-Thread ...). Das Einschalten des Overlays startet auch
die Aufzeichnung.

### 4. Stoppen und den Bericht lesen

Beenden Sie das Spielen und klicken Sie auf **Stoppen und Bericht schreiben**. Der Bericht öffnet sich im Fenster (dieselbe HTML-Datei,
die ein Browser zeigt). Sein Anfang beantwortet drei Fragen: **Ist es in Ordnung, wo hakt es, und was ist zuerst zu tun**.

![The report in the profiler window](../images/de/client-report.png)
<sub>Szene: Lyra Starter Game (nicht enthalten). Im Editor gemessen; für endgültige Werte einen gepackten Development-Build verwenden.</sub>

Einige Sekunden später ergänzt der Bericht **Was die Zeit gekostet hat**, gelesen aus dem mit aufgezeichneten Unreal-Insights-Trace:
welche Engine-Scopes die zusätzliche Zeit jedes Rucklers enthielten und wohin die Zeit eines Frames geht.

![What took the time](../images/de/client-report-causes.png)

### 5. Eine Sache ändern und vergleichen

Folgen Sie **Was zuerst zu verbessern ist**, ändern Sie eine Sache, dann **Erneut aufnehmen** (gleiche Map, Länge und Einstellungen)
oder nehmen Sie dieselbe Route selbst auf, wählen Sie beide Berichte mit Strg+Klick aus und klicken Sie auf
**Die zwei ausgewählten vergleichen**.

![What to improve first](../images/de/client-report-advice.png)

### Weitere Wege zu einem Bericht

| Wie | Was zu tun ist |
| --- | --- |
| Jede Spielsitzung für sich | **Jede Spielsitzung aufzeichnen** (Profiler-Fenster oder **Werkzeuge > GM Client Profiler**). Jede PIE-Sitzung wird aufgezeichnet, und ihr Bericht wird am Ende geschrieben (nur PIE-Frames). |
| Beim Spielen | **Strg+Umschalt+F12** startet die Aufzeichnung oder stoppt sie und speichert den Bericht. **Strg+F12** öffnet das Menü im Spiel. |
| Gepacktes Spiel oder `-game` | Siehe [In einem gepackten Spiel](#in-einem-gepackten-spiel): eine Schaltfläche in der Ecke, ein Menü oder `-GMClientProfilerReportAfter=60 -GMClientProfilerQuit`. |
| Konsole | `gm.ClientProfiler.Start`, dann `gm.ClientProfiler.Stop` (schreibt den Bericht). |

Berichte werden nach `<Project>/Saved/Profiling/GMClientProfiler/` als `<Zeit>_<Name>_<Map>_<Game|Editor|Server>_<Prozess>.html`
geschrieben (Name und Map nur, wenn vorhanden; die Map ist die gespielte, auch bei einer im Editor gestarteten Aufnahme mit einer
Spielsitzung darin), daneben eine CSV-Datei und eine JSON-Zusammenfassung. Jede Aufnahme hat einen eigenen Ordner, `Captures/<Zeit>_..._<Prozess>/`, mit ihren Berichten, CSV, JSON-Zusammenfassung,
Unreal-Insights-Trace und Ruckler-Screenshots; die Seiten der Prüfung liegen in `Checks/`.

**Aufnahmen benennen** („Bosskampf, Schatten niedrig“) im Profiler-Fenster, mit `gm.ClientProfiler.CaptureName <Text>` oder
`-GMClientProfilerName=<Text>`: Der Name erscheint oben im Bericht, im Dateinamen und in der Liste der Berichte.

## Das Menü im Spiel

**Strg+F12** öffnet ein Menü über dem Spiel, im Editor gespielt und in gepackten Spielen: anhalten und speichern, jetzt einen Bericht
speichern und weiter aufzeichnen, eine Markierung setzen, das Overlay, die Ziel-Bildrate, Unreal Insights, den neuesten Bericht.
Klicken Sie auf eine Zeile oder drücken Sie ihre Nummer; Esc schließt es, und das Spiel läuft weiter.

![The menu in the game](../images/de/client-menu.png)
<sub>Szene: Lyra Starter Game (nicht enthalten).</sub>

## Das Profiler-Fenster

- Es öffnet sich als Tab in voller Größe neben dem Level-Editor.
- Ist das Fenster an einer schmalen Stelle angedockt, rücken die Optionen und die Liste über den Bericht.
- Kann ein Bericht nicht geschrieben werden (Datenträger voll, kein Schreibzugriff), sagt das Fenster warum und wo; die Aufzeichnung
  bleibt erhalten, und **Stoppen und Bericht schreiben** versucht es erneut.
- Erste Zeile: Profiling starten, Stoppen und Bericht schreiben, der Name der nächsten Berichte, Marker. Wurde die letzte Aufnahme ohne
  Bericht gestoppt, fragt Starten, ob dieser zuerst geschrieben werden soll (nichts wird ohne Nachfrage verworfen; Jede Spielsitzung
  aufzeichnen schreibt ihn von selbst).
- Zweite Zeile, für den angezeigten Bericht: **Erneut aufnehmen**, **Die zwei ausgewählten vergleichen**, Als Baseline festlegen,
  Mit Baseline vergleichen, In Unreal Insights öffnen, Im Browser öffnen, **Zip zum Teilen erstellen**, **Löschen**, Berichtsordner öffnen.
- Links die Optionen, fast alle als Kontrollkästchen: Jede Spielsitzung aufzeichnen, Overlay, Ziel-Bildrate, Unreal Insights.
  Sie werden für Projekt und Benutzer gespeichert.
- Während der Aufzeichnung: eine Live-Zeile mit der Aufnahmezeit, der typischen (mittleren) und schlechtesten Zeit der letzten 120 Frames
  und der Zahl der Ruckler. Das sind schnelle Live-Werte; maßgeblich ist der Bericht.
- Links unten alle Berichte dieses Projekts, die neuesten zuerst: aus dem Editor, aus `-game`- und `-server`-Läufen, gepackte Builds in
  `Saved/StagedBuilds` und mit **Gepackten Build hinzufügen...** hinzugefügte Ordner. Jede Zeile zeigt Name oder Map, wann, was lief,
  wie lange, die typischen fps, die Ruckler und einen farbigen Punkt (blau im Budget, gelb zeitweise darüber, rot über dem Budget).
  Ein neuer Bericht wird angezeigt, sobald er geschrieben ist, es sei denn, Sie haben einen älteren ausgewählt.
- Unter der Liste eine **Notiz** zum angezeigten Bericht (was Sie geändert haben, die Route): als `<Bericht>.note.txt` gespeichert und
  in der Liste angezeigt.
- **Erneut aufnehmen** nimmt noch einmal unter denselben Bedingungen wie der angezeigte Bericht auf (Map, Länge, die Einstellungen zu
  Beginn), mit ihm als Baseline, in einem eigenständigen Spiel dieses Projekts; bei einem gepackten Build werden stattdessen die
  Startoptionen kopiert.
- **Die zwei ausgewählten vergleichen** (zwei Berichte mit Strg+Klick): Der ältere ist die Baseline. Neben den geprüften Werten zeichnet
  der Vergleich die Frame-Arbeit beider Läufe in ein Diagramm, jeden Frame vom schnellsten zum langsamsten sortiert, sodass sich
  unterschiedlich lange Läufe fair vergleichen lassen.
- **Zip zum Teilen erstellen** legt Bericht, Zusammenfassung, CSV, Notiz und Ruckler-Screenshots in ein Zip daneben (ein
  Unreal-Insights-Trace bleibt draußen: er kann groß sein). **Löschen** entfernt die ausgewählten Berichte mit diesen Dateien, nach Rückfrage.
- Rechts der ausgewählte Bericht: dieselbe HTML-Datei, die Sie im Browser öffnen würden, also identische Werte.
  **Im Browser öffnen** öffnet ihn dort (zum Drucken oder Teilen). Auf einer Plattform ohne die Web-Ansicht des Editors listet das
  Fenster die Berichte und öffnet sie im Browser.
Endet der Prozess mit Frames, die noch in keinem Bericht sind, wird zuerst der Bericht geschrieben (`gm.ClientProfiler.AutoReportOnExit 1`).

Die Optionen stehen auch unter **Projekteinstellungen > Plugins > GM Client Profiler** (**Werkzeuge > GM Client Profiler > Optionen...**).

![The options in Project Settings](../images/de/client-settings.png)

## In einem gepackten Spiel

Funktioniert in jeder Konfiguration außer Shipping (Debug, DebugGame, Development, Test). Nichts muss eingerichtet werden:

- Eine **kleine Schaltfläche in einer Ecke** des Spiels zeigt, dass dieser Build gemessen werden kann, ob aufgezeichnet wird und welche
  Taste das Menü öffnet. Sie erscheint nicht beim Spielen im Editor, in Läufen mit `-unattended` und auf Servern.
- **Strg+F12** öffnet das **Menü** (oder klicken Sie auf die Schaltfläche in der Ecke, wenn das Spiel die Maus zeigt): Aufzeichnung
  starten und stoppen, Bericht speichern, Marker setzen, Werte auf dem Bildschirm, Ziel-Bildrate, Unreal Insights, den neuesten Bericht
  oder seinen Ordner öffnen. Klicken Sie oder drücken Sie die Nummer vor einer Zeile; Esc schließt es. Das Spiel läuft weiter; solange
  das Menü offen ist, gehört die Maus ihm, danach wieder dem Spiel.
- **Strg+Umschalt+F12** startet die Aufzeichnung bzw. stoppt sie und speichert den Bericht, ohne Menü.
- **Bei jedem Start dieses Spiels aufzeichnen** im Menü: Danach genügt es, das Spiel zu starten. Normales Schließen speichert den Bericht.
  Was das Menü einstellt, wird in `Options.ini` im Ordner gespeichert, der `Captures/` enthält.
- In der Befehlszeile: `-GMClientProfiler` zeichnet ab dem Start auf, `-GMClientProfilerReportAfter=60 -GMClientProfilerQuit` zeichnet
  60 s auf und beendet, `-GMClientProfilerMenu` öffnet das Menü, `-GMClientProfilerCornerButton=0` blendet die Schaltfläche aus
  (`=1` zeigt sie überall).

Die Berichte liegen im eigenen Ordner des gepackten Spiels: `<package>/<Game>/Saved/Profiling/GMClientProfiler/`. Das Profiler-Fenster
im Editor listet die von Builds in `Saved/StagedBuilds` des Projekts; für jeden anderen Ort verwenden Sie dort
**Gepackten Build hinzufügen...**.

## Auf einen Blick

Der Anfang jedes Berichts beantwortet vor jeder Tabelle drei Fragen: **Ist es in Ordnung, wo hakt es, und was ist zuerst zu tun**.

- **Zustand in einem Wort und einem Satz**: *Gut*, *Zeitweise darüber* oder *Über dem Budget*, mit der typischen Frame-Arbeit gegenüber
  dem Frame-Budget als Balken („Typische Frame-Arbeit 6.6 ms von 16.7 ms Frame-Budget (60 fps): 40 %“).
- **Der Weg**: die Fragen, die eine erfahrene Entwicklerin stellt, mit der Antwort dieser Aufnahme hervorgehoben und den nicht gegebenen
  Antworten klein, sodass der Bericht auch die Reihenfolge der Fragen lehrt. Zum Beispiel *Passen die Frames ins Budget? zeitweise nicht*
  &rarr; *Wie liegen die Frames darüber? Ruckler (6)* &rarr; *Was verursachte die Ruckler? Laden von Assets* &rarr; *Was zuerst tun?
  Assets laden, bevor sie gebraucht werden* (ein Link zu diesem Rat). Eine Aufnahme, die meist über dem Budget liegt, fragt stattdessen
  *Was bremst?* (GPU, Game-Thread, Render-Thread, RHI-Thread oder keine einzelne Einheit).
- **Die wichtigsten Werte**: typischer Frame und fps, die langsamsten 1 %, der Anteil über dem Budget, Ruckler und wie ruckelig es wirkt
  (Frames, die stark vom vorherigen abweichen). Jeder andere Kennwert ist einen Klick darunter.

![At a glance](../images/de/client-report-glance.png)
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
Die Namen sind die eigenen Scope-Namen der Engine: Funktionen, Render-Passes sowie Actor- und Komponenten-Ticks nach Objektname ohne
Nummer (`BP_Enemy_C` für `BP_Enemy_C_3`). Im Editor aktualisiert sich der Bericht von selbst; ein gepacktes Spiel kann keine Traces
lesen, also sagt sein Bericht das, und der Trace wird gelesen, wenn dieser Bericht im Profiler-Fenster des Editors geöffnet wird (mit
seiner `.utrace` daneben). Schalten Sie den Trace aus (`gm.ClientProfiler.Insights 0`, `-GMClientProfilerInsights=0` oder das
Kontrollkästchen), wenn nur die Frame-Werte zählen: Er fügt jedem Frame einige Prozent Arbeit hinzu und schreibt einige MB pro Sekunde.
Die JSON-Zusammenfassung enthält dasselbe unter `causes`.

## Prüfen, was hier die Zeit kostet

**Prüfen, was hier die Zeit kostet** im Profiler-Fenster (beim Spielen; oder `gm.ClientProfiler.Experiment` in der Konsole eines Spiels)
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
`-GMClientProfilerExperiment=gpu|cpu|all` (`-GMClientProfilerExperimentAfter=<s>`, Standard 10, und `-GMClientProfilerQuit`, um nach dem
Schreiben der Seite zu beenden).

![The result of a check](../images/de/client-check.png)
<sub>Szene: Lyra Starter Game (nicht enthalten).</sub>

## Unreal Insights

**Trace für Unreal Insights aufzeichnen** im Profiler-Fenster ist standardmäßig an (`-GMClientProfilerInsights` oder `=<Channels>` in
der Befehlszeile eines gepackten Builds): Ein Trace startet und stoppt mit jeder Aufnahme, und der Bericht liest ihn (siehe oben). Die
`.utrace`-Datei wird neben den Bericht geschrieben, der Bericht nennt sie, und jeder Ruckler und jeder Marker ist darin ein Lesezeichen.
**In Unreal Insights öffnen** öffnet den Trace des angezeigten Berichts.

- **Was**: Kontrollkästchen für die üblichen Channels, Schnellauswahl (Leicht, Normal, Laden, Rendering, Netzwerk), jeder andere Channel
  des Prozesses unter **Andere Channels** und eine freie Liste eigener Einträge (Channels oder Presets, wie bei `-trace=`). Namen, die
  nicht aufgezeichnet werden können, werden direkt dort aufgeführt. Als „nur beim Start“ markierte Channels (Speicherzuweisungen)
  brauchen stattdessen `-trace=` in der Befehlszeile.
- **Wie viel**: größte Datei (Standard 2048 MB) und längste Zeit. Am Limit stoppt nur der Trace; die Aufnahme läuft weiter.
- **Teile**: Das Lesen eines Traces braucht etwa 9 MB Speicher pro MB Trace. Konnte der freie Speicher beim Start keinen Trace in Größe
  des Limits lesen, wird der Trace in Teilen geschrieben (`trace.utrace`, `trace.part2.utrace`, ...), jeder klein genug zum Lesen, und
  der Bericht liest sie nacheinander (gemessen: ein 682-MB-Trace in 128-MB-Teilen wurde mit etwa 1.3 GB Speicher gelesen; seine Werte
  stimmen mit einer Ein-Datei-Aufnahme derselben Szene überein). Mit genug Speicher bleibt es eine Datei. **Trace bei wenig Arbeitsspeicher
  aufteilen** im Profiler-Fenster (standardmäßig an) oder `gm.ClientProfiler.InsightsPartMB` (0 = so, -1 = immer eine Datei, N = Teile
  von N MB). Der Moment zwischen zwei Teilen (ein oder zwei Frames) fehlt im Trace; In Unreal Insights öffnen öffnet den ersten Teil.
- Genau die gewählten Channels werden aufgezeichnet; ihr vorheriger Zustand wird danach wiederhergestellt.
- Einen Trace, den schon jemand anderes aufzeichnet (der von GM Net Profiler, die Trace-Schaltfläche des Editors, `-trace=` in der
  Befehlszeile), wird nie gestoppt oder neu gestartet. Die Aufnahme verwendet ihn stattdessen: Ruckler werden darin als Lesezeichen
  gesetzt, Channels, die diese Aufnahme braucht und die er nicht aufzeichnet, werden für die Aufnahme eingeschaltet (danach wieder aus),
  und der Bericht liest seine Frames aus der Datei (oder den Dateien) dieses Traces. Der Bericht nennt diese Datei; sie wird mit dem
  Bericht nicht gelöscht. Ein Trace, der an einen Trace-Server statt in eine Datei geht, kann danach nicht gelesen werden.
- Ein Bericht, der geschrieben wird, während die Aufnahme weiterläuft (`-GMClientProfilerReportAfter` ohne `-GMClientProfilerQuit`, oder
  ein während der Aufnahme aus Konsole oder Menü geschriebener Bericht), liest seinen Trace, wenn die Aufnahme stoppt (Lesen kostet
  Speicher und einen CPU-Kern, was sich in den noch aufgezeichneten Frames zeigen würde). Wird das Spiel vorher geschlossen, liest ihn
  das Öffnen des Berichts im Profiler-Fenster.
- Tracing kostet in jedem Frame etwas. Die Einstellungen des Laufs im Bericht sagen, ob es an war, damit Läufe mit und ohne nicht
  versehentlich verglichen werden; der Frame, in dem der Trace startete, bleibt aus den Werten heraus.
- **Als Startoptionen kopieren** kopiert die Befehlszeile, die in einem gepackten Development-Build oder Server genauso aufzeichnet.

## KI-Assistenten (MCP, UE 5.8+)

Ab Unreal Engine 5.8 gibt das Plugin KI-Assistenten (Claude, Cursor, VS Code Copilot oder jedem MCP-Client) über den
Model-Context-Protocol-Server der Engine Lesezugriff auf Ihre Aufzeichnungen. Fragen Sie in normalen Worten, zum Beispiel
„Warum hat mein Spiel in der letzten Aufzeichnung geruckelt?“, „Was ist auf dem Game Thread am teuersten?“ oder „Hat meine
Änderung es verschlechtert?“; der Assistent ruft die Werkzeuge unten auf und antwortet aus Ihren Aufzeichnungen.

Einmal einrichten:

1. **Model Context Protocol** aktivieren (Bearbeiten > Plugins, Experimental) und den Editor neu starten.
2. Seinen Server starten: Projekteinstellungen > Plugins > Model Context Protocol > **Auto Start Server**, oder den Editor
   mit `-ModelContextProtocolStartServer` starten. Er lauscht auf `http://127.0.0.1:8000/mcp` (nur lokale Verbindungen).
3. Den Assistenten mit dieser Adresse verbinden. Claude Code: `claude mcp add --transport http unreal http://127.0.0.1:8000/mcp`

Die Werkzeuge liegen im Toolset `GMClientProfilerToolset` (die Werkzeugsuche der Engine listet es unter `list_toolsets`):

| Werkzeug | Beantwortet |
|---|---|
| ListCaptures | Aufzeichnungen, neueste zuerst (Filter nach Rolle: Editor, Game, Client, Server) |
| GetCaptureSummary | Kennzahlen (p50, p99, 1% low, Hitches) und die empfohlenen Korrekturen mit ihren Belegen |
| GetHitchCauses | Ursachen nach Zahl der erklärten Hitches und je Hitch-Frame der Aufrufpfad bis zum gewachsenen Scope |
| GetHotPaths | Je Thread die Scopes mit der meisten eigenen Zeit, der Aufrufbaum und die Zeit nach Art der Arbeit |
| GetMetricTimeline | Jede Metrik pro Frame (Frame, Threads, GPU, GC, Laden, PSO, Speicher) im Zeitverlauf |
| CompareCaptures | Vorher/nachher je Metrik, Regressionsurteil, Warnungen bei nicht vergleichbaren Läufen, Vergleichsseite |
| GetRecordingStatus, StartRecording, StopRecording | Play In Editor aufzeichnen (der Assistent fragt vor dem Aufzeichnen) |

Aufrufpfade der Hitches und Hot Paths gibt es nur in Aufzeichnungen mit einem Unreal-Insights-Trace.

Hinweise:

- Bis auf das Aufzeichnen nur lesend: Die Werkzeuge lesen die Berichte in `Saved/Profiling/GMClientProfiler` und ändern
  sonst nichts.
- Der MCP-Server und sein Port gehören zum Model-Context-Protocol-Plugin von Unreal und laufen nur, wenn Sie es aktivieren
  und starten; GM Client Profiler selbst öffnet keinen Port. Berichte verlassen Ihren Rechner nur, wenn Ihr Assistent sie sendet.
- Unter 5.8 hängt das Plugin vom experimentellen Engine-Plugin **Toolset Registry** ab, das der Editor dann aktiviert (mit
  Python Editor Script Plugin, Editor Scripting Utilities und File Sandbox). Um sie ausgeschaltet zu lassen, entfernen Sie
  die Module `GMClientProfilerCoreMCP` und `GMClientProfilerMCP` sowie den Eintrag `ToolsetRegistry` aus `GMClientProfiler.uplugin`.
- Nur Editor, nur Windows. Die Versionen des Plugins für UE 5.4 bis 5.7 enthalten das Toolset nicht.

## Sprachen

Die Editor-Menüs, das Profiler-Fenster und Benachrichtigungen folgen der Sprache des Editors. Enthalten: Englisch, Koreanisch, Japanisch,
vereinfachtes Chinesisch, Deutsch und Französisch. Das Overlay im Spiel verwendet dieselbe Sprache wie die Berichte, egal welche Sprachen
Ihr Spiel hat; `gm.ClientProfiler.OverlayLanguage en` (oder `ko`) wählt eine. Jeder HTML-Bericht enthält alle diese Sprachen in einer
Datei: Die Schaltflächen oben rechts wechseln ohne Skript zwischen ihnen, und der Bericht öffnet in der Sprache dessen, der ihn
geschrieben hat (im Editor die Sprache des Editors, in einem Spiel oder Server die des Betriebssystems). CSV- und JSON-Dateien sind immer
Englisch, damit Skripte und CI überall dieselben Schlüssel lesen. Das Plugin fügt der Sprachliste Ihres Spiels nie eine Sprache hinzu.

## Den Bericht lesen

Der Bericht beginnt mit einem einzeiligen Urteil (zum Beispiel „Im Budget“ oder was den Frame begrenzt), den Kennwerten und Links zu
jedem Teil, dann **Was zuerst zu verbessern ist** (die drei wichtigsten Ratschläge vollständig, der Rest einen Klick entfernt), das
Frame-Diagramm und die Ruckler. Die langen Tabellen (jeder Channel, jede Einstellung des Laufs) kommen zuletzt. Ein Wert für die
langsamsten 1 % / 0.1 %, der aus zu wenigen Frames stammt (unter 100 / 1000), ist ausgegraut und sagt das. Dann:

- **Einstellungen des Laufs** (gegen Ende; eine Zeile oben sagt, ob sich etwas geändert hat): die Einstellungen, die die Werte prägen,
  wie sie beim Start der Aufnahme waren: Bildraten-Limit, VSync, Größe des Spiel-Viewports, Screen Percentage, dynamische Auflösung,
  Anti-Aliasing- / Upscaling-Methode, jede Skalierbarkeitsgruppe, Methode für Global Illumination und Reflexionen, Virtual Shadow Maps,
  Nanite, Raytracing. Unveränderte Nachbarn mit demselben Wert teilen sich eine Zeile. Jede Änderung während der Aufnahme wird mit Zeit
  und Frame (der Frame, an dessen Ende sie zuerst gesehen wurde) aufgeführt und oben in einer Warnung genannt, weil Werte von vor und
  nach einer Änderung nicht vergleichbar sind.
  Ein Wert, der sich in der ersten Sekunde einer Aufnahme einpendelt (ein Spiel, das beim Start eigene Einstellungen anwendet), gilt als
  Startwert. Eine Einstellung, die beim Start der Aufnahme noch nicht verfügbar ist (noch kein Spiel-Viewport oder Net Driver), wird mit
  dem Wert aufgeführt, den sie hatte, als sie erstmals verfügbar wurde, und mit diesem Zeitpunkt; verfügbar oder nicht verfügbar werden
  zählt nicht als Änderung. Upscaler von Drittanbietern (DLSS, FSR, XeSS) werden nicht aufgeführt: Die Konsolenvariablen ihrer Plugins
  unterscheiden sich zwischen Versionen. Die JSON-Zusammenfassung enthält dieselbe Liste unter `settings`, jeweils mit fester `id`
  (dem Namen der Konsolenvariablen).
- **Frame-Arbeit**: Frame-Zeit minus der Zeit, die die Engine absichtlich wartete (Bildraten-Limit; VSync wird nicht getrennt), gegen das
  Budget aus `gm.ClientProfiler.TargetFPS` (Standard 60). Zeigt, wie viele Frames über dem Budget lagen und welche Einheit (Game-Thread,
  Render-Thread, RHI-Thread oder GPU) die Grenze war.
- **Ruckler**: jeder Frame länger als `HitchMultiplier` x Budget, jeweils mit der Einheit, die am stärksten über ihren typischen Wert
  stieg, in Worten („GPU: 76.6 ms mehr als üblich, 4 Frames später gemeldet“). Weil die Engine einige Einheiten ein paar Frames zu spät
  meldet, lassen sich unter jedem Ruckler die Werte jeder Einheit für so viele Zeilen öffnen, wie ihre gemessene Verzögerung beträgt:
  Game-Thread in der Ruckler-Zeile N, Render- und RHI-Thread N .. N+4, GPU N .. N+6. Dann der Kontext direkt nach dem Ruckler (Garbage
  Collection, synchrone Ladevorgänge, Async-Load-Flushes, Map-Ladevorgänge). Ein Ruckler so nah am Ende der Aufnahme, dass sein Fenster
  nicht vollständig war, ist mit `*` markiert.
  Über der Tabelle zählt **Was die Ruckler gemeinsam hatten** die Ruckler beim Spielen danach, was mit ihnen aufgezeichnet wurde:
  *gemessene* Ursachen (Garbage-Collection-Zeit im Ruckler-Frame mit ihrem Anteil an der Zeit dieser Ruckler; synchrone Paket-Ladevorgänge;
  Async-Load-Flushes; ab UE 5.8 langsame Erstellung von Shader-Pipelines (PSO)) und *Hinweise*, die zu der Zeit nur liefen
  (laufende PSO-Kompilierungen, mit dem Anteil aller anderen Frames, in denen sie ebenfalls liefen; asynchrones Laden), dazu wie viele
  nichts Aufgezeichnetes hatten und welche Einheit am stärksten über ihren typischen Wert stieg. Ein Ruckler zählt in jeder zutreffenden
  Zeile; Hinweise sind prüfenswert, kein Beweis. Die JSON-Zusammenfassung enthält dasselbe unter `hitchCauses` (feste IDs).
  **Unreal Insights**: Jeder Ruckler (und jeder Marker) ist auch ein Lesezeichen in einem gleichzeitig aufgezeichneten Insights-Trace
  (`-trace=default` oder `trace.start` in der Konsole). Der Bericht sagt, wie viele Ruckler als Lesezeichen gesetzt sind und in welcher
  Trace-Datei (nur der Dateiname, nie der Ordner), sodass Sie den Trace öffnen und direkt zu ihnen springen können. Ohne Trace sagt er,
  wie man einen aufzeichnet.

  ![Hitches](../images/de/client-report-hitches.png)

- **Wo die Frames langsam waren**: die meistgespielte Map von oben, in Zellen geteilt (etwa 32 entlang der längeren Seite, mindestens 1 m).
  Jede Zelle ist nach der typischen Frame-Arbeit (Mittelwert) der von dort gerenderten Frames gefärbt: Der Farbton sagt, wie sie sich zum
  Budget verhält (bis 75 %, 100 %, 150 %, mehr), die Helligkeit, wo sie zwischen der schnellsten und langsamsten Zelle dieser Aufnahme
  liegt, sodass langsamere Bereiche auch dann hervortreten, wenn alles im Budget ist. Ruckler sind rote Punkte, die Route eine graue Linie,
  und die fünf langsamsten Zellen werden mit Koordinaten aufgeführt, die Sie in den Editor einfügen können. Die Zeit eines Frames gehört zum
  Frame vor der Zeile, in der sie gemeldet wird, daher wird sie dort platziert, wo die Kamera für diesen Frame war. Braucht einen lokalen
  Spieler (nicht auf einem Dedicated Server); Zellen mit weniger als 10 Frames bleiben leer.
- **Unter gleichen Bedingungen erneut aufnehmen**: die Startoptionen, die dieselbe Map ungefähr gleich lange aufnehmen, mit den Einstellungen,
  mit denen diese Aufnahme begann, und diesem Bericht als Baseline (Erneut aufnehmen im Profiler-Fenster führt sie für dieses Projekt aus).
  Einstellungen, die ein Spiel selbst anwendet (sein Optionsmenü, gespeicherte Benutzereinstellungen), können sie überschreiben.
- **Was die Begriffe bedeuten** (am Ende): jede Statistik und jeder Begriff des Berichts in einfachen Worten.
- **Marker**: Beschriftungen, die Sie mit `gm.ClientProfiler.Marker <Text>` hinzugefügt haben.
- **Kanäle** (eingeklappt): Mittel, typisch (P50), hoch (95 % der Frames darunter oder gleich, P95), selten hoch (99 %, P99) und Spitze
  jedes Channels, mit dem, was er misst, und der Engine-Quelle, aus der er gelesen wird.
- **Gesamte Sitzung**: Trends pro Zeitabschnitt über den ganzen Lauf (auch über die Historie im Speicher hinaus), z. B. Speicherwachstum
  pro Minute. Jede Linie wird über die längste Strecke ohne Map-Ladevorgang angepasst (ein Ladevorgang ändert den Speicher in einer Stufe,
  was kein Wachstum ist); dafür braucht es dort mindestens 2 Minuten. Stetiges Wachstum (R² mindestens 0.5; Speicher mindestens 1 % und
  4 MB, Zeiten 5 % und 0.5 ms; in jedem Viertel der Strecke steigend, sodass einzelne Stufen nicht zählen) wird auch oben im Bericht als
  **... wuchs weiter** gezeigt.

Map-Ladevorgänge, die Aufwärmphase (`-GMClientProfilerWarmup=<Sekunden>`) und Frames, in denen der Profiler selbst während der Aufnahme
einen Bericht schrieb (das Menü, `ExportHtml`), werden gezeigt, aber aus Budget-, Ruckler- und Tiefstwerten herausgehalten.
Unreal-Insights-Lesezeichen werden bei Rucklern und Markern gesetzt, sodass ein gleichzeitig aufgezeichneter Trace bei diesen Frames
geöffnet werden kann.

## Kanäle

| Channel | Was es ist | Engine-Quelle |
| --- | --- | --- |
| Frame | Echte Frame-Zeit, einschließlich der Wartezeit eines Bildraten-Limits | `FApp::GetCurrentTime() - GetLastTime()`, derselbe Rohwert wie `stat unit` Frame |
| Frame (work) | Frame minus der absichtlichen Wartezeit der Engine | Frame - `FApp::GetIdleTime()` |
| Idle (limiter) | Für `t.MaxFPS` oder einen festen Zeitschritt geschlafene Zeit | `FApp::GetIdleTime()` |
| Game thread | Arbeitszeit des Game-Threads | `GGameThreadTime` (`stat unit` Game) |
| Render thread | Arbeitszeit des Render-Threads | `GRenderThreadTime` (`stat unit` Draw) |
| RHI thread | Arbeitszeit des RHI-Threads (wenn ein eigener RHI-Thread läuft) | `GRHIThreadTime` (`stat unit` RHIT) |
| GPU | Arbeitszeit der GPU jedes GPU-Frames, jeder Frame genau einmal und in Reihenfolge | Die GPU-Frame-Zeit-Historie der Engine, die Werte hinter `stat unit` GPU |
| Draw calls / Primitives | Draw Calls und Dreiecke eines aktuellen Frames | `GNumDrawCallsRHI` / `GNumPrimitivesDrawnRHI` (CSV `RHI/DrawCalls`) |
| Dynamic resolution | Primäre Screen Percentage des Frames (nur bei aktiver dynamischer Auflösung) | Derselbe Aufruf und Punkt wie CSV `DynamicResolutionPercentage` |
| Memory (physical / committed), System memory free | Working Set und Committed Memory des Prozesses, freier physischer Speicher | Der Speicher-Snapshot der Engine pro Frame |
| GC, Sync package loads, Async load flushes, Map load | Garbage-Collection-Zeit und Lade-Ereignisse im Frame | Engine-Delegates |
| PSO compiles in progress | Shader-Pipelines (PSOs), die im Hintergrund kompiliert werden oder warten: PSO-Precaching und aufgezeichnete Pipeline-Caches | `PipelineStateCache::NumActivePrecacheRequests()` + `GetNumActivePipelinePrecompileTasks()` |
| Slow PSO creations | PSOs, die der Renderer sofort brauchte und die länger als `r.PSO.RuntimeCreationHitchThreshold` (20 ms) dauerten. UE 5.8+; frühere Engines halten den Zähler privat, daher als nicht gemessen gezeigt | `PipelineStateCache::GetPSORuntimeCreationStats()` (CSV `PSO/GraphicsPSOHitch` + `PSO/ComputePSOHitch`) |
| Camera X / Y / Z | Kameraposition am Ende des Frames (cm), in der CSV und für „Wo die Frames langsam waren“; keine Statistik | Erster lokaler Spieler: Camera Manager, sonst Pawn, sonst View Point |
| Profiler overhead | Zeit, die der Profiler selbst im Frame verbrauchte (typischerweise deutlich unter 0.05 ms) | Um seine eigene Abtastung herum gemessen |

Die Engine erzeugt einige dieser Werte asynchron, daher zeigt eine Zeile sie für einen früheren Frame. Gemessen mit Ein-Frame-Lastspitzen
auf UE 5.6 und 5.8: Render- und RHI-Thread 2-4 Frames, Draw Calls und Primitives 3-4 Frames, GPU etwa 5 Frames (4-6) und 1-3 Frames für
die GPU-Kosten eines GPU-verursachten Rucklers. Dieselbe Verzögerung haben `stat unit` und `stat RHI`; Mittelwerte und typische / hohe
Werte sind nicht betroffen, und die Ruckler-Tabelle schaut für jede Einheit weit genug voraus.
Die dynamische Auflösung wird wie im Engine-CSV in die Zeile des Frames geschrieben, für den sie gewählt wurde.

## Konsolenbefehle und Variablen

| Befehl | |
| --- | --- |
| `gm.ClientProfiler.Start` | Aufzeichnung jedes Frames starten |
| `gm.ClientProfiler.Stop` | Stoppen und den HTML-Bericht schreiben |
| `gm.ClientProfiler.Menu` | Das Menü im Spiel öffnen oder schließen |
| `gm.ClientProfiler.Report [frames]` | Statistik jedes Channels ins Log schreiben |
| `gm.ClientProfiler.ExportHtml [path]` / `ExportCsv [path]` | Den Bericht / jeden gespeicherten Frame schreiben |
| `gm.ClientProfiler.Marker <text>` | Einen beschrifteten Marker in diesem Frame setzen |
| `gm.ClientProfiler.Experiment [gpu\|cpu\|all]` / `ExperimentCancel` | Prüfen, was hier die Zeit kostet, durch Ausschalten (oben) / abbrechen |
| `gm.ClientProfiler.CaptureName <text>` | Die nächsten Berichte benennen (auch `-GMClientProfilerName=<text>`) |

| Variable | Standard | |
| --- | --- | --- |
| `gm.ClientProfiler.TargetFPS` | 60 | Ziel-Bildrate, aus der das Budget kommt (30, 60, 90, 120, ...) |
| `gm.ClientProfiler.HitchMultiplier` | 2 | Ein Frame, der so viel Mal länger als das Budget ist, ist ein Ruckler |
| `gm.ClientProfiler.WarmupSeconds` | 0 | Sekunden am Anfang, die aus Budget- und Ruckler-Werten herausbleiben |
| `gm.ClientProfiler.BufferFrames` | 216000 | Meiste Frames, die ein Bericht umfasst, die neuesten bleiben (eine Stunde bei 60 fps; ältere zählen weiter in Gesamte Sitzung). Speicher wächst mit der Aufnahme: (Channels + 2) x 8 Byte pro Frame, etwa 45 MB für eine Stunde bei 60 fps |
| `gm.ClientProfiler.Overlay` | 0 | 0 aus, 1 kompakt, 2 detailliert. Einschalten startet die Aufzeichnung, wenn nichts aufgezeichnet wird; eine später gestoppte Aufnahme bleibt gestoppt |
| `gm.ClientProfiler.MenuKey` / `RecordKey` | Ctrl+F12 / Ctrl+Shift+F12 | Tastenkürzel: das Menü; starten / stoppen und speichern |
| `gm.ClientProfiler.OverlayKey` / `OverlayReportKey` | (keins) | Tastenkürzel: Overlay durchschalten; Bericht speichern, ohne zu stoppen |
| `gm.ClientProfiler.CornerButton` | -1 | Die Schaltfläche in der Ecke: -1 = in nicht unbeaufsichtigt laufenden Spielen, 0 = nie, 1 = auch beim Spielen im Editor |
| `gm.ClientProfiler.OverlayScale` | 1 | Overlay-Größe zusätzlich zur UI-Skalierung des Spiels (0.5-4). Bei 1 wird sein Text nie kleiner als 1:1 Pixel gezeichnet und überschreitet nie den Viewport |
| `gm.ClientProfiler.OverlayLanguage` | (leer) | Sprache des Overlays (`en`, `ko`); leer = wie die Berichte |
| `gm.ClientProfiler.HitchScreenshots` | 0 | 1 = Screenshot nach jedem Ruckler (höchstens einer pro 5 s, 50 pro Sitzung) |
| `gm.ClientProfiler.Insights` | 1 | 1 = mit jeder Aufnahme einen Unreal-Insights-Trace aufzeichnen und für den Bericht lesen; 0 = kein Trace |
| `gm.ClientProfiler.InsightsChannels` / `InsightsExtra` | cpu,gpu,frame,log,bookmark,region / (leer) | Was der Trace aufzeichnet |
| `gm.ClientProfiler.InsightsMaxMB` / `InsightsMaxSeconds` | 2048 / 0 | Der Trace stoppt bei dieser Größe / Zeit (0 = kein Limit) |
| `gm.ClientProfiler.InsightsNamedEvents` | 0 | 1 = auch jeden Stat-Scope als Named Event aufzeichnen |
| `gm.ClientProfiler.InsightsPartMB` | 0 | Trace in Teilen: 0 = nur, wenn der freie Speicher keinen ganzen Trace lesen könnte, -1 = immer eine Datei, N = Teile von N MB |
| `gm.ClientProfiler.RecordPIE` | 0 | Wie Jede Spielsitzung aufzeichnen |
| `gm.ClientProfiler.AutoReportOnExit` | 1 | Nicht berichtete Frames schreiben, wenn der Prozess endet |

## Befehlszeile und CI

| Flag | |
| --- | --- |
| `-GMClientProfiler` | Aufzeichnung beim Start beginnen |
| `-GMClientProfilerReportAfter=<seconds>` | Den Bericht so viele Sekunden nach dem Start schreiben (schließt Aufzeichnung ein) |
| `-GMClientProfilerQuit` | Nach diesem Bericht beenden |
| `-GMClientProfilerCI` | Auch eine JSON-Zusammenfassung schreiben und bewerten; mit `-Quit` ist der Exit-Code 0 (bestanden) oder 1 (nicht bestanden) |
| | Mit `-Quit` bedeutet Exit-Code 2, dass eine Berichtsdatei nicht geschrieben werden konnte (kein Ergebnis) |
| `-GMClientProfilerMaxOverBudget=<percent>` | CI-Limit für Frames über dem Budget (Standard 5) |
| `-GMClientProfilerMaxHitches=<count>` | CI-Limit für Ruckler (Standard 0) |
| `-GMClientProfilerBaseline=<report .json or .html>` | Mit einem früheren Bericht vergleichen; im CI-Modus lässt eine Verschlechterung den Lauf scheitern |
| `-GMClientProfilerMaxRegression=<percent>` | Um wie viel ein geprüfter Wert schlechter sein darf als die Baseline (Standard 10) |
| `-GMClientProfilerMaxMemoryGrowth=<MB per minute>` | CI: scheitern, wenn der Speicher schneller als dies weiter wächst (braucht 2 Minuten Spiel ohne Map-Ladevorgang, sonst scheitert der Lauf als nicht geprüft) |
| `-GMClientProfilerWarmup=<seconds>` | Die ersten Sekunden aus der Bewertung lassen |
| `-GMClientProfilerInsights[=<channels>]` | Einen Unreal-Insights-Trace mit der Aufnahme aufzeichnen (`=0`: keinen; auch `InsightsMaxMB=`, `InsightsMaxSeconds=`, `InsightsNamedEvents=`) |
| `-GMClientProfilerExperiment=<gpu\|cpu\|all>` | Die Prüfung, was die Zeit kostet, ausführen (`ExperimentAfter=<s>`, Standard 10; mit `-GMClientProfilerQuit` beenden, wenn ihre Seite geschrieben ist) |
| `-GMClientProfilerOverlay=<1|2>` | Das Overlay von Anfang an zeigen |
| `-GMClientProfilerMenu` / `-GMClientProfilerCornerButton=<0|1>` | Das Menü beim Start öffnen / die Schaltfläche in der Ecke aus- oder einblenden |
| `-GMClientProfilerScreenshot` | Mit dem Bericht einen Engine-Screenshot des Spielfensters speichern |

Beispiel für eine Performance-Schranke in einer Build-Pipeline:

```
UnrealEditor.exe MyGame.uproject /Game/Maps/Benchmark -game -GMClientProfilerReportAfter=120 ^
  -GMClientProfilerQuit -GMClientProfilerCI -GMClientProfilerWarmup=15 -GMClientProfilerMaxOverBudget=2
```

`-CI`, `-Max*` und `-Quit` brauchen `-ReportAfter`; ohne werden sie ignoriert, und das Log sagt das.

Im CI-Modus sagt die letzte Zeile des Profilers im Log alles, zum Beispiel
`[GM Client Profiler] FAIL: 7.20% of frames over budget (max 5.00%) | report: C:\...\20260101_...html`.

Mit `-Quit` wird zuerst der Bericht geschrieben, dann fährt die Engine herunter. Auf einem Rechner, dessen Treiber-Shader-Cache für das
Spiel noch leer ist (ein erster Lauf), stellt die Engine vor dem Prozessende jedes PSO fertig, das sie noch precacht, was Minuten dauern
kann; das tut sie auch ohne dieses Plugin. Das Log sagt, wie viele übrig sind. Geben Sie einem CI-Schritt genug Zeit, oder starten Sie
das Spiel einmal vorher.

### Vergleich mit einer Baseline

Jeder Bericht schreibt seine JSON-Zusammenfassung daneben, sodass jeder frühere Bericht die Baseline sein kann. Legen Sie sie mit
`-GMClientProfilerBaseline=<Pfad>`, `gm.ClientProfiler.Baseline <Pfad>` oder **Als Baseline festlegen** im Profiler-Fenster fest
(für das Projekt gemerkt). Jeder neue Bericht hat dann einen Abschnitt **Vergleich mit der Baseline** und das JSON ein `baseline`-Objekt.
Die Werte verwenden nur Spielzeilen (Map-Ladevorgänge, Aufwärmen und Berichtsschreiben ausgenommen); niedriger ist besser:

| Wert | Geprüft |
| --- | --- |
| Frame-Arbeit, typisch (Median) | ja |
| Frame-Zeit, 99 % darunter (P99) | ja |
| Langsamste 1 % der Frames, Mittel (1% low) | ja |
| Ruckler pro Minute Spiel | ja, wenn sie um mindestens 0.5 pro Minute stiegen **und** der Lauf mindestens 3 Ruckler mehr hatte, als die Rate der Baseline vorhersagt (damit ein oder zwei Ruckler in einem kurzen Lauf ihn nicht scheitern lassen) |
| Frames über dem Budget | nur angezeigt (ein Anteil; kleine Läufe schwanken stark) |

Ein geprüfter Wert, der um mehr als `MaxRegression` Prozent (Standard 10) schlechter ist, ist eine Verschlechterung; im CI-Modus lässt
sie den Lauf scheitern (Exit-Code 1), ebenso eine Baseline, die nicht gelesen werden kann. Der Abschnitt listet auch, was sich zwischen
den beiden Läufen unterscheidet (Map, Build, Engine, Budget, Einstellungen des Laufs zu Beginn, während eines Laufs geänderte
Einstellungen), weil ein solcher Vergleich unfair sein kann. **Mit Baseline vergleichen** vergleicht den angezeigten Bericht mit der
Baseline; **Die zwei ausgewählten vergleichen** vergleicht zwei beliebige geschriebene Berichte. Der Vergleich zeichnet auch die
Frame-Arbeit beider Läufe, jeden Spiel-Frame vom schnellsten zum langsamsten sortiert. Verwenden Sie für beide Läufe dieselbe Map, Route
und Dauer: Kurze Läufe sind verrauscht, geben Sie der Schranke also genug Spielzeit.

## Marker aus dem Spielcode

Das Plugin ist nicht Teil von Shipping-Builds, daher darf der Spielcode nicht direkt dagegen linken. Ein Marker über die Konsole
funktioniert in jeder Konfiguration ohne Modulabhängigkeit (in Shipping existiert der Befehl einfach nicht):

```cpp
#include "HAL/IConsoleManager.h"

#if !UE_BUILD_SHIPPING
IConsoleManager::Get().ProcessUserConsoleInput(TEXT("gm.ClientProfiler.Marker Boss fight starts"), *GLog, nullptr);
#endif
```

## Genauigkeit

Das Plugin schätzt nichts: Es liest die eigenen Werte der Engine an der Stelle, an der die Engine sie erzeugt.
Es wurde Frame für Frame mit dem in derselben Sitzung laufenden CSV-Profiler der Engine abgeglichen, auf einem leeren Level, einer
Stressszene mit Tausenden Objekten im Bild und echtem Spiel in Lyra (5.8, und 5.6 gepackt mit der Engine aus dem Epic Games Launcher):

- Zeit von Game-, Render- und RHI-Thread sowie Speicher: identische Werte im selben Frame.
- Draw Calls und Primitives: Jede Zeile entspricht einem Wert, den das Engine-CSV innerhalb von 0-4 Zeilen davon aufzeichnete (beide
  lesen denselben asynchron veröffentlichten Zähler, zu unterschiedlichen Zeitpunkten).
- GPU: jeder GPU-Frame einmal und in Reihenfolge aufgezeichnet, abgeglichen mit einem unabhängigen Leser der GPU-Frame-Historie der Engine.
  (Das CSV der Engine liest pro Frame einen einzigen Wert neu, wiederholt also manche GPU-Frames und verpasst andere; auf 5.6 kann es für
  einen Frame auch 0 Draw Calls schreiben.)
- Frame-Zeit: typischerweise innerhalb von Mikrosekunden zum eigenen Frame-Timer des CSV-Profilers (gepacktes Lyra 5.6 beim Spielen:
  Median 8 us, 98 % der Frames innerhalb 0.1 ms), ohne Drift über eine Sitzung. Die beiden Timer schneiden Frames an leicht
  unterschiedlichen Punkten, sodass ein einzelner Frame neben einem Ruckler ein paar Millisekunden mit seinem Nachbarn tauschen kann;
  die laufende Summe bleibt innerhalb 1 ms.
- DirectX 11 und Vulkan ebenso wie DirectX 12 (5.8-Editor-Spiel und ein gepacktes Lyra-5.6-Spiel): Game-, Render- und RHI-Thread,
  Speicher und Draw Calls wie oben; jeder GPU-Frame einmal und in Reihenfolge (16977 von 16977 unter DirectX 11, 6275 von 6275 unter Vulkan).
- Was die Zeit gekostet hat: Die GPU-Pass-Zeiten ergeben zusammen die GPU-Zeit des Berichts (5.55 gegenüber 5.60 ms in 5.8, 7.85 gegenüber
  7.93 ms in 5.6 mit Lumen auf Async Compute). Absichtlich erzeugte bekannte Probleme werden benannt: ein Actor-Tick von 25 ms (jeder
  von ihm verursachte Ruckler wird ihm zugeordnet), Garbage Collection, eine Actor-Klasse, die die Bandbreite füllt
  (`Tools/check_recommendations.ps1`). Die Prüfung gibt dieselbe Antwort von der anderen Seite: Das Ausschalten der Ticks dieses Actors
  spart 25.3 ms, und das Ausschalten der Wolken spart, was der Trace für ihren Pass gemessen hat (1.34 gegenüber 1.32 ms)
  (`Tools/check_experiment.ps1`).

## Grenzen

- Problem der UE-5.8-Engine: Ein gepacktes Development- oder Test-Spiel, ein Client oder Server, der den Unreal-Insights-Channel `cpu`
  aufgezeichnet hat, endet beim Schließen mit Exit-Code 777003 statt 0, nach einem normalen Herunterfahren mit allen geschriebenen Dateien
  (eine Engine-Prüfung der Trace-Puffer pro Thread während der globalen Destruktoren; das eigene `-trace=cpu` der Engine tut dasselbe;
  geprüft auf 5.8.4, nicht auf 5.6.1). Hat dieser Profiler den Channel eingeschaltet, endet der Prozess stattdessen nach dem Herunterfahren
  der Engine mit seinem eigenen Code: 0, oder mit `-GMClientProfilerQuit` im CI-Modus 1 / 2. Ein von jemand anderem gestarteter Trace
  (`-trace=cpu`) endet weiterhin mit 777003; der Profiler ändert das Ende von Prozessen nicht, die er nicht getract hat (auch nicht von Commandlets).
- Das Trace-Lesen nennt Scopes, die die Engine aufzeichnet: Kosten innerhalb eines Scopes ohne eigenen (eine lange Blueprint-Funktion,
  die aus einem Tick aufgerufen wird) erscheinen als dieser Tick; `InsightsNamedEvents` fügt jeden Stat-Scope hinzu (mehr Details, mehr
  Kosten). Ein Trace stoppt bei `InsightsMaxMB` (2048 MB, Minuten Spiel): Ruckler danach sagen „nicht im Trace“. Das Lesen eines Traces
  braucht freien Speicher von etwa dem 8- bis 9-Fachen seiner Größe (gemessen: ein 1346-MB-Trace belegte beim Lesen 10.7 GB, danach
  freigegeben); mit weniger freiem Speicher beim Start wird der Trace in Teilen geschrieben (siehe Unreal Insights), und wenn dann nicht
  einmal ein Teil gelesen werden kann, wird er nicht gelesen, und der Bericht sagt das (erneutes Öffnen im Profiler-Fenster versucht es noch einmal).
- Während ein Trace gelesen wird, ist das `LogTraceServices`-Log der Engine stummgeschaltet (UE 5.6 protokolliert um wenige Mikrosekunden
  vertauschte GPU-Zeitstempel als Fehler und korrigiert sie selbst; eine Pipeline, die bei Log-Fehlern scheitert, würde bei jeder Aufnahme
  scheitern). Danach wird es auf seine Startstufe zurückgesetzt.
- Die Prüfung schaltet Dinge im laufenden Spiel aus: Eine Funktion, von der etwas anderes abhängt (Wolken und Himmelsatmosphäre), zeigt
  beide Kosten, und Spiellogik kann sich anders verhalten, während Ticks aus sind.
- Die VSync-Wartezeit ist in Frame enthalten, nicht getrennt gezeigt.
- Render- und RHI-Thread-Zeit (wie in `stat unit`) enthalten weiterhin die Zeit, die diese Threads auf die GPU warteten. Urteil und Rat
  prüfen daher zuerst die GPU, dann den RHI-Thread, vor den Threads, die sie versorgen; bestätigen Sie eine GPU-Grenze, indem Sie
  `r.ScreenPercentage` kurz senken.
- DirectX 11: Die Engine misst die GPU vom Ende eines Frames bis zum Ende des nächsten (Leerlauf eingeschlossen), und der Treiber hält
  Render- und RHI-Thread an, während die GPU im Rückstand ist, sodass alle drei etwa so lang sind wie der Frame, was auch immer ihn begrenzt
  (gemessen in 5.8 mit einer Last auf jedem nacheinander; 5.6 misst die GPU genauso). Die Game-Thread-Zeit ist weiterhin exakt. Das Urteil
  sagt dann „Render-Thread, RHI-Thread oder GPU“, statt eines zu raten, und ein Ruckler wird nie anhand dieser Zeiten einem der drei zugeordnet.
  Mit dem Trace (standardmäßig an) findet der Bericht dann heraus, welcher: Die GPU-Passes im Trace sind ihre echte Arbeit (ohne die Zeit,
  in der sie untätig war oder beim Present wartete), und ist die GPU ausgeschlossen, enthalten die Zeiten von Render- und RHI-Thread ihre
  Wartezeiten nicht mehr. Gemessen mit einer Last auf jedem nacheinander (5.8): Der Trace benannte Render-Thread, RHI-Thread und GPU
  korrekt; die GPU-Passes kamen auf 9.8-12.1 ms, wo DirectX 12 in derselben Szene 9.2-10.1 ms GPU-Arbeit maß. Ohne Trace sagt der Rat,
  wie man es herausfindet (DirectX 12 oder `r.ScreenPercentage`). Die Werte selbst entsprechen weiterhin denen von `stat unit`.
- Vulkan: In manchen Frames veröffentlicht die Engine keine neue Render-Thread-Zeit (in etwa einem Viertel der Frames gesehen, während
  Pipelines kompiliert wurden); diese Zeilen bleiben leer, statt den letzten Wert zu wiederholen.
- Ist auch GM Net Profiler installiert, zeigt der Channel Profiler overhead jedes Produkts nur dessen eigene Kosten; die Summe ist beides
  zusammen (gemessen in Lyra 5.8: etwa 7 + 6 us pro Frame). Beide lesen identische Frame-Werte.
- UE 5.4 und 5.5: Der Trace dieser Engines hat keine GPU-Passes, daher zeigt *Was die Zeit gekostet hat* keinen GPU-Teil, und unter
  DirectX 11 wird die Render-Seite nicht von der GPU getrennt (der Bericht sagt *nicht gemessen*). Unter Vulkan veröffentlichen diese
  Engines nur in wenigen Frames eine GPU-Zeit; der Bericht zeigt die GPU dann als nicht gemessen und sagt, was man versuchen kann
  (`-dx12`; auf 5.4 auch `r.Vulkan.UseCmdBufferTimingForGPUTime=1`).
- Keine Daten auf einem Dedicated Server oder mit `-nullrhi` für Rendering-Channels (die Engine berechnet sie nur, während sie einen
  Viewport zeichnet). Verwenden Sie auf Servern GM Net Profiler.
