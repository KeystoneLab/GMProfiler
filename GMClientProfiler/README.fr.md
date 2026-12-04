# GM Client Profiler

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-Hans.md) · [Deutsch](README.de.md) · **Français**

> **À propos de la traduction :** cette page est une traduction de l’original anglais et n’a pas encore été relue par un locuteur natif. Si quelque chose sonne mal ou semble faux, c’est l’[original anglais](README.md) qui fait foi. Signalez-le dans les [Issues](https://github.com/dgaplove123/GMProfiler/issues) et nous le corrigerons.

Temps de frame, threads game / rendu / RHI, GPU, draw calls, mémoire, chargements et saccades pour les jeux Unreal Engine,
enregistrés à chaque frame et écrits dans un rapport HTML à lire dans un navigateur ou directement dans l’éditeur.
Le rapport dit en mots simples si le jeu va bien, où ça coince et quoi faire en premier.
Aucune configuration, aucun compte, aucun réseau.

![The overlay while playing](../images/fr/client-overlay.png)
<sub>Scène : Lyra Starter Game, un projet d’exemple d’Epic Games (non inclus).</sub>

Chaque valeur est lue depuis la même source moteur que `stat unit` et le profileur CSV du moteur, et a été comparée frame par frame
avec eux (voir [Précision](#précision)).

- Moteurs : Unreal Engine 5.4 à 5.8, Windows (Win64). Comparé au moteur sur 5.6.1 et 5.8.4 dans l’éditeur, avec `-game` et dans des jeux
  empaquetés, et sur 5.4, 5.5 et 5.7 dans l’éditeur et avec `-game`. Graphismes : DirectX 12, DirectX 11 et Vulkan (ce que DirectX 11
  et 5.4 / 5.5 ne permettent pas de savoir est dans [Limites](#limites)).
  Sous Linux, il ne compile aucun code : un serveur dédié Linux d’un projet où il est activé se compile et tourne quand même (testé sur
  5.8.4 avec GM Net Profiler, qui mesure les serveurs).
- Outil de développement uniquement : le plugin est exclu des builds Shipping. Il n’ouvre aucun port réseau et n’envoie rien nulle part.
- Fonctionne avec GM Net Profiler (préfixe de console, raccourcis et coin d’overlay différents).
- UE 5.8 et plus : les assistants IA (Claude, Cursor, tout client MCP) peuvent lire vos enregistrements et en lancer un : voir [Assistants IA (MCP, UE 5.8+)](#assistants-ia-mcp-ue-58).

## Votre premier rapport en cinq minutes

### 1. L’activer

Installez-le depuis Fab, ouvrez votre projet, activez **GM Client Profiler** dans **Édition > Plugins** et redémarrez l’éditeur
(ou copiez le dossier `GMClientProfiler` dans le dossier `Plugins` de votre projet). Un bouton **Client** apparaît à côté de **Jouer**.

![The Client button next to Play](../images/fr/client-toolbar.png)

### 2. Ouvrir la fenêtre du profileur

Cliquez sur **Client** (ou **Outils > GM Client Profiler > Ouvrir la fenêtre du profileur**). Elle s’ouvre dans un onglet à côté de
l’éditeur de niveau : les options à gauche, la liste des rapports en dessous, le rapport à droite.

![The profiler window](../images/fr/client-window.png)

### 3. Enregistrer en jouant

Cliquez sur **Démarrer le profilage**, puis sur **Jouer**, et jouez la partie que vous voulez mesurer. Pendant l’enregistrement, le
bouton affiche **REC** et la durée, et la fenêtre montre en direct les valeurs des dernières frames.

![Recording](../images/fr/client-recording.png)

Choisissez **Compact** ou **Détaillé** sous *Overlay dans la vue de jeu* pour voir les valeurs dans le jeu lui-même : le temps de frame
par rapport au budget, s’il tient dedans, et ce qui limite la frame (GPU, thread game...). Activer l’overlay démarre aussi l’enregistrement.

### 4. Arrêter et lire le rapport

Arrêtez de jouer et cliquez sur **Arrêter et écrire le rapport**. Le rapport s’ouvre dans la fenêtre (le même fichier HTML qu’affiche
un navigateur). Son début répond à trois questions : **est-ce que ça va, où ça coince, et quoi faire en premier**.

![The report in the profiler window](../images/fr/client-report.png)
<sub>Scène : Lyra Starter Game (non inclus). Mesuré dans l’éditeur ; pour les chiffres définitifs, utilisez un build Development empaqueté.</sub>

Quelques secondes plus tard, le rapport ajoute **Ce qui a pris le temps**, lu dans la trace Unreal Insights enregistrée en même temps :
quels scopes du moteur contenaient le temps en plus de chaque saccade, et où va le temps d’une frame.

![What took the time](../images/fr/client-report-causes.png)

### 5. Changer une chose et comparer

Suivez **Que faut-il améliorer en premier**, changez une chose, puis **Enregistrer à nouveau** (même carte, durée et réglages) ou
enregistrez vous-même le même parcours, sélectionnez les deux rapports avec Ctrl+clic et cliquez sur **Comparer les deux sélectionnés**.

![What to improve first](../images/fr/client-report-advice.png)

### Autres façons d’obtenir un rapport

| Comment | Quoi faire |
| --- | --- |
| Chaque session de jeu à part | **Enregistrer chaque session de jeu** (fenêtre du profileur ou **Outils > GM Client Profiler**). Chaque session PIE est enregistrée et son rapport est écrit à la fin (frames PIE uniquement). |
| En jouant | **Ctrl+Maj+F12** démarre l’enregistrement, ou l’arrête et enregistre le rapport. **Ctrl+F12** ouvre le menu dans le jeu. |
| Jeu empaqueté ou `-game` | Voir [Dans un jeu empaqueté](#dans-un-jeu-empaqueté) : un bouton dans un coin, un menu, ou `-GMClientProfilerReportAfter=60 -GMClientProfilerQuit`. |
| Console | `gm.ClientProfiler.Start`, puis `gm.ClientProfiler.Stop` (écrit le rapport). |

Les rapports sont écrits dans `<Project>/Saved/Profiling/GMClientProfiler/` sous le nom `<heure>_<nom>_<carte>_<Game|Editor|Server>_<processus>.html`
(nom et carte seulement s’il y en a ; la carte est celle jouée, y compris pour une capture lancée dans l’éditeur contenant une session de jeu),
avec un CSV et un résumé JSON à côté. Chaque enregistrement a son propre dossier, `Captures/<heure>_..._<processus>/`, avec ses rapports, CSV, résumé JSON,
trace Unreal Insights et captures d’écran des saccades ; les pages de la vérification sont dans `Checks/`.

**Nommez vos captures** (« Combat de boss, ombres basses ») dans la fenêtre du profileur, avec `gm.ClientProfiler.CaptureName <texte>` ou
`-GMClientProfilerName=<texte>` : le nom apparaît en haut du rapport, dans son nom de fichier et dans la liste des rapports.

## Le menu dans le jeu

**Ctrl+F12** ouvre un menu par-dessus le jeu, en jeu dans l’éditeur comme dans les jeux empaquetés : arrêter et enregistrer, enregistrer
un rapport maintenant et continuer, ajouter un repère, l’overlay, la fréquence d’images cible, Unreal Insights, le rapport le plus récent.
Cliquez sur une ligne ou appuyez sur son numéro ; Échap le ferme et le jeu continue.

![The menu in the game](../images/fr/client-menu.png)
<sub>Scène : Lyra Starter Game (non inclus).</sub>

## La fenêtre du profileur

- Elle s’ouvre dans un onglet pleine taille à côté de l’éditeur de niveau.
- Si la fenêtre est ancrée dans un endroit étroit, les options et la liste passent au-dessus du rapport.
- Si un rapport ne peut pas être écrit (disque plein, pas d’accès en écriture), la fenêtre dit pourquoi et où ; l’enregistrement est
  conservé et **Arrêter et écrire le rapport** réessaie.
- Première ligne : Démarrer le profilage, Arrêter et écrire le rapport, le nom des prochains rapports, les marqueurs. Si la dernière
  capture a été arrêtée sans rapport, Démarrer demande s’il faut l’écrire d’abord (rien n’est jeté sans demander ; Enregistrer chaque
  session de jeu l’écrit de lui-même).
- Deuxième ligne, pour le rapport affiché : **Enregistrer à nouveau**, **Comparer les deux sélectionnés**, Définir comme référence,
  Comparer à la référence, Ouvrir dans Unreal Insights, Ouvrir dans le navigateur, **Créer un zip à partager**, **Supprimer**,
  Ouvrir le dossier des rapports.
- À gauche, les options, presque toutes sous forme de cases à cocher : Enregistrer chaque session de jeu, overlay, fréquence d’images
  cible, Unreal Insights. Elles sont conservées par projet et par utilisateur.
- Pendant l’enregistrement : une ligne en direct avec la durée de capture, le temps typique (médian) et le pire des 120 dernières frames,
  et le nombre de saccades. Ce sont des valeurs rapides ; le rapport fait référence.
- En bas à gauche, tous les rapports de ce projet, les plus récents d’abord : depuis l’éditeur, des exécutions `-game` et `-server`, des
  builds empaquetés dans `Saved/StagedBuilds`, et des dossiers ajoutés avec **Ajouter un build empaqueté...**. Chaque ligne montre le nom
  ou la carte, quand, ce qui a tourné, combien de temps, les fps typiques, les saccades et un point de couleur (bleu dans le budget, jaune
  parfois au-delà, rouge au-delà du budget).
  Un nouveau rapport s’affiche dès qu’il est écrit, sauf si vous en avez choisi un plus ancien.
- Sous la liste, une **note** pour le rapport affiché (ce que vous avez changé, le parcours) : gardée dans `<rapport>.note.txt` et
  affichée dans la liste.
- **Enregistrer à nouveau** enregistre encore une fois dans les mêmes conditions que le rapport affiché (carte, durée, réglages de départ),
  avec lui comme référence, dans un jeu autonome de ce projet ; pour un build empaqueté, il copie à la place les options de lancement.
- **Comparer les deux sélectionnés** (Ctrl+clic sur deux rapports) : le plus ancien est la référence. En plus des valeurs vérifiées, la
  comparaison trace le travail par frame des deux exécutions dans un même graphique, chaque frame triée de la plus rapide à la plus lente,
  pour comparer équitablement des exécutions de durées différentes.
- **Créer un zip à partager** place le rapport, son résumé, le CSV, la note et les captures de saccades dans un zip à côté (une trace
  Unreal Insights est laissée de côté : elle peut être grosse). **Supprimer** retire les rapports sélectionnés avec ces fichiers, après confirmation.
- À droite, le rapport sélectionné : le même fichier HTML que vous ouvririez dans un navigateur, donc des valeurs identiques.
  **Ouvrir dans le navigateur** l’y ouvre (pour l’imprimer ou le partager). Sur une plateforme sans la vue web de l’éditeur, la fenêtre
  liste les rapports et les ouvre dans votre navigateur.
Si le processus se termine avec des frames qui ne sont pas encore dans un rapport, le rapport est écrit d’abord (`gm.ClientProfiler.AutoReportOnExit 1`).

Les options se trouvent aussi dans **Paramètres du projet > Plugins > GM Client Profiler** (**Outils > GM Client Profiler > Options...**).

![The options in Project Settings](../images/fr/client-settings.png)

## Dans un jeu empaqueté

Fonctionne dans toutes les configurations sauf Shipping (Debug, DebugGame, Development, Test). Rien à configurer :

- Un **petit bouton dans un coin** du jeu indique que ce build peut être mesuré, s’il enregistre et quelle touche ouvre le menu.
  Il n’apparaît pas en jeu dans l’éditeur, dans les exécutions avec `-unattended` ni sur les serveurs.
- **Ctrl+F12** ouvre le **menu** (ou cliquez sur le bouton du coin quand le jeu affiche la souris) : démarrer et arrêter l’enregistrement,
  enregistrer un rapport, ajouter un repère, chiffres à l’écran, fréquence d’images cible, Unreal Insights, ouvrir le rapport le plus
  récent ou son dossier. Cliquez, ou appuyez sur le numéro devant une ligne ; Échap le ferme. Le jeu continue ; tant que le menu est
  ouvert la souris lui appartient, ensuite elle revient au jeu comme avant.
- **Ctrl+Maj+F12** démarre l’enregistrement, ou l’arrête et enregistre le rapport, sans le menu.
- **Enregistrer à chaque lancement de ce jeu** dans le menu : il suffit ensuite de lancer le jeu. Le fermer normalement enregistre le
  rapport. Ce que règle le menu est gardé dans `Options.ini`, dans le dossier qui contient `Captures/`.
- En ligne de commande : `-GMClientProfiler` enregistre dès le démarrage, `-GMClientProfilerReportAfter=60 -GMClientProfilerQuit`
  enregistre 60 s puis quitte, `-GMClientProfilerMenu` ouvre le menu, `-GMClientProfilerCornerButton=0` masque le bouton (`=1` l’affiche partout).

Les rapports sont dans le dossier propre au jeu empaqueté : `<package>/<Game>/Saved/Profiling/GMClientProfiler/`. La fenêtre du profileur
dans l’éditeur liste ceux des builds dans `Saved/StagedBuilds` du projet ; pour tout autre emplacement, utilisez-y
**Ajouter un build empaqueté...**.

## En un coup d’œil

Le début de chaque rapport répond à trois questions avant tout tableau : **est-ce que ça va, où ça coince, et quoi faire en premier**.

- **L’état en un mot et une phrase** : *Bon*, *Parfois au-delà* ou *Au-delà du budget*, avec le travail par frame typique par rapport
  au budget de frame sous forme de barre (« Travail par frame typique 6.6 ms sur un budget de frame de 16.7 ms (60 fps) : 40 % »).
- **Le chemin** : les questions que pose un développeur expérimenté, avec la réponse donnée par cette capture mise en évidence et les
  réponses qu’elle n’a pas données en petit, si bien que le rapport enseigne aussi l’ordre des questions. Par exemple *Les images
  tiennent-elles dans le budget ? parfois non* &rarr; *Comment les images dépassent-elles ? saccades (6)* &rarr; *Qu’est-ce qui a causé
  les saccades ? chargement d’assets* &rarr; *Que faire d’abord ? Charger les assets avant qu’ils soient nécessaires* (un lien vers ce
  conseil). Une capture qui dépasse le budget la plupart du temps demande plutôt *Qu’est-ce qui freine ?* (GPU, thread game, thread de
  rendu, thread RHI, ou aucune unité seule).
- **Les valeurs qui comptent le plus** : frame typique et fps, le 1 % le plus lent, la part au-delà du budget, les saccades, et à quel
  point cela paraît saccadé (frames très différentes de la précédente). Toutes les autres valeurs du résumé sont à un clic en dessous.

![At a glance](../images/fr/client-report-glance.png)
<sub>Scène : Lyra Starter Game (non inclus).</sub>

## Que faut-il améliorer en premier

Chaque rapport commence par des conseils tirés de ses propres valeurs, les plus importants d’abord. Chaque entrée nomme les valeurs sur
lesquelles elle repose et dit si elles sont **mesurées** ou seulement **à vérifier** ; quand les valeurs le permettent, elle dit aussi ce
qu’une amélioration peut apporter au mieux (par exemple quelle unité sera la prochaine limite). Quand rien ne va mal, elle le dit, avec le
temps restant. Des notes en dessous disent ce qui pourrait rendre les valeurs trompeuses (mesure dans l’éditeur, capture courte, réglages
changés pendant la capture). Les conseils ne voient pas votre code : changez une chose, réenregistrez le même parcours et comparez à la
référence. Le résumé JSON contient la même chose sous `recommendations` (identifiants stables).

## Ce qui a pris le temps (d’après la trace)

Chaque capture enregistre par défaut une trace Unreal Insights, et juste après l’écriture du rapport la trace est lue en arrière-plan
(quelques secondes pour quelques minutes de jeu). Le rapport est alors réécrit avec une section **Ce qui a pris le temps**, une ligne sous
le conseil correspondant (« plus de temps propre sur le thread game : `BP_Enemy_C` 3.2 ms ... ») et, sous chaque ligne du tableau des
saccades, la chaîne de scopes qui contenait le temps en plus de cette saccade :

- **Saccades : où était le temps en plus** : pour chaque saccade en jeu, le thread (game, rendu, threads de tâches ou GPU) avec le plus de
  travail en plus par rapport à une frame typique, puis le scope le plus interne qui en contient l’essentiel. Regroupé, pour que
  « 22 saccades sur 22 : `UWorld_Tick` &rsaquo; `ConditionalCollectGarbage` » saute aux yeux.
- **Où va le temps d’une image** : thread game, thread de rendu, threads de tâches et passes GPU sous forme d’arbres des plus gros scopes,
  par frame en moyenne, avec le plus grand temps propre. Les temps des passes GPU ne comptent que le temps où le GPU travaille (leur somme
  donne la valeur GPU du rapport) ; le calcul asynchrone est affiché à côté de la file graphique.
- **Par type de travail** : pour le thread game et les threads de tâches, leur temps propre réparti entre garbage collection et chargement,
  animation, physique, mouvement, réseau, IA et navigation, effets et son, UI, script Blueprint et autre, avec les plus gros scopes de
  chacun. Une répartition grossière par nom de scope (`ABP_...`, `CharacterMovement`, `NetDriver`, `Niagara`...) : un scope nommé d’après
  une classe d’acteur ou de composant compte comme autre, quoi qu’il fasse.
- **Les images GPU les plus lentes** : ce qui a augmenté dans les 5 % de frames GPU les plus lentes par rapport aux frames typiques.
Les noms sont les propres noms de scopes du moteur : fonctions, passes de rendu, et ticks d’acteurs et de composants par nom d’objet sans
son numéro (`BP_Enemy_C` pour `BP_Enemy_C_3`). Dans l’éditeur, le rapport se met à jour tout seul ; un jeu empaqueté ne peut pas lire les
traces, donc son rapport le dit et la trace est lue quand ce rapport est ouvert dans la fenêtre du profileur de l’éditeur (avec son
`.utrace` à côté). Désactivez la trace (`gm.ClientProfiler.Insights 0`, `-GMClientProfilerInsights=0`, ou la case à cocher) si seules
les valeurs de frame comptent : elle ajoute quelques pour cent de travail à chaque frame et écrit quelques Mo par seconde. Le résumé JSON
contient la même chose sous `causes`.

## Vérifier ce qui coûte le temps ici

**Vérifier ce qui coûte le temps ici** dans la fenêtre du profileur (en jouant ; ou `gm.ClientProfiler.Experiment` dans la console d’un
jeu) mesure en désactivant les choses une par une, là où vous vous trouvez :

- **GPU**, jeu en pause pour que l’image reste la même : demi-résolution, ombres dynamiques, illumination globale et réflexions Lumen
  (si utilisées), translucidité, post-traitement, brouillard, nuages, atmosphère du ciel, particules, skeletal meshes, static meshes,
  paysage, feuillage, occlusion ambiante, decals, réflexions en espace écran.
- **Thread game**, jeu en marche : les ticks des classes d’acteurs qui tickent le plus souvent (pawns contrôlés par le joueur,
  contrôleurs et acteurs du framework de jeu restent actifs), puis ceux des classes de composants les plus courantes.

Chaque interrupteur est mesuré entre deux périodes où tout est actif ; la variation est l’écart à leur moyenne, et l’écart entre ces deux
périodes est montré comme bruit. Tout est remis en place après chacun (environ une minute au total). Le résultat est une page dans la
liste des rapports. Désactiver montre ce que quelque chose coûte ici, pas comment le rendre moins cher, et les coûts se recouvrent.
Pas pendant un enregistrement (cela s’y mélangerait). En ligne de commande : `-GMClientProfilerExperiment=gpu|cpu|all`
(`-GMClientProfilerExperimentAfter=<s>`, 10 par défaut, et `-GMClientProfilerQuit` pour quitter une fois la page écrite).

![The result of a check](../images/fr/client-check.png)
<sub>Scène : Lyra Starter Game (non inclus).</sub>

## Unreal Insights

**Enregistrer une trace Unreal Insights** dans la fenêtre du profileur est activé par défaut (`-GMClientProfilerInsights`, ou
`=<canaux>`, sur la ligne de commande d’un build empaqueté) : une trace démarre et s’arrête avec chaque capture, et le rapport la lit
(voir plus haut). Le fichier `.utrace` est écrit à côté du rapport, le rapport le nomme, et chaque saccade et chaque marqueur y est un
signet. **Ouvrir dans Unreal Insights** ouvre la trace du rapport affiché.

- **Quoi** : des cases à cocher pour les canaux courants, des choix rapides (Léger, Normal, Chargement, Rendu, Réseau), tous les autres
  canaux du processus sous **Autres canaux**, et une liste libre (canaux ou préréglages, comme pour `-trace=`). Les noms qui ne peuvent
  pas être enregistrés sont listés sur place. Les canaux marqués « au démarrage seulement » (allocations mémoire) demandent `-trace=` en
  ligne de commande à la place.
- **Combien** : plus gros fichier (2048 Mo par défaut) et plus longue durée. À la limite, seule la trace s’arrête ; la capture continue.
- **Parties** : lire une trace demande environ 9 Mo de mémoire par Mo de trace. Quand la mémoire libre au départ ne permettait pas de lire
  une trace aussi grosse que la limite, la trace est écrite en parties (`trace.utrace`, `trace.part2.utrace`, ...), chacune assez petite
  pour être lue, et le rapport les lit l’une après l’autre (mesuré : une trace de 682 Mo en parties de 128 Mo a été lue avec environ
  1.3 Go de mémoire ; ses valeurs correspondent à une capture en un seul fichier de la même scène). Avec assez de mémoire, elle reste en
  un seul fichier. **Découper la trace si la mémoire manque** dans la fenêtre du profileur (activé par défaut), ou
  `gm.ClientProfiler.InsightsPartMB` (0 = ainsi, -1 = toujours un seul fichier, N = parties de N Mo). L’instant entre deux parties (une
  ou deux frames) n’est pas dans la trace ; Ouvrir dans Unreal Insights ouvre la première partie.
- Exactement les canaux choisis sont enregistrés ; leur état d’avant est rétabli ensuite.
- Une trace que quelqu’un d’autre enregistre déjà (celle de GM Net Profiler, le bouton de trace de l’éditeur, `-trace=` en ligne de
  commande) n’est jamais arrêtée ni redémarrée. La capture l’utilise à la place : les saccades y sont mises en signets, les canaux dont
  cette capture a besoin et qu’elle n’enregistre pas sont activés pour la capture (désactivés ensuite), et le rapport lit ses frames dans
  le ou les fichiers de cette trace. Le rapport nomme ce fichier ; il n’est pas supprimé avec le rapport. Une trace envoyée à un serveur de
  traces au lieu d’un fichier ne peut pas être lue ensuite.
- Un rapport écrit pendant que la capture continue (`-GMClientProfilerReportAfter` sans `-GMClientProfilerQuit`, ou un rapport écrit depuis
  la console ou le menu pendant l’enregistrement) lit sa trace quand la capture s’arrête (la lecture prend de la mémoire et un cœur de
  processeur, ce qui se verrait dans les frames encore enregistrées). Si le jeu est fermé avant, ouvrir le rapport dans la fenêtre du
  profileur la lit.
- Le traçage ajoute un coût à chaque frame. Les réglages de l’exécution du rapport disent s’il était actif, pour ne pas comparer par
  erreur des exécutions avec et sans ; la frame où la trace a démarré est exclue des valeurs.
- **Copier comme options de lancement** copie la ligne de commande qui enregistre de la même façon dans un build Development empaqueté
  ou un serveur.

## Assistants IA (MCP, UE 5.8+)

À partir d’Unreal Engine 5.8, le plugin donne aux assistants IA (Claude, Cursor, VS Code Copilot ou tout client MCP) un
accès en lecture à vos enregistrements via le serveur Model Context Protocol du moteur. Posez vos questions simplement, par
exemple « Pourquoi mon jeu a-t-il saccadé dans le dernier enregistrement ? », « Qu’est-ce qui coûte le plus sur le game
thread ? » ou « Ma modification a-t-elle empiré les choses ? » ; l’assistant appelle les outils ci-dessous et répond à partir
de vos enregistrements.

Configuration, une seule fois :

1. Activez **Model Context Protocol** (Édition > Plugins, Experimental) et redémarrez l’éditeur.
2. Démarrez son serveur : Paramètres du projet > Plugins > Model Context Protocol > **Auto Start Server**, ou lancez l’éditeur
   avec `-ModelContextProtocolStartServer`. Il écoute sur `http://127.0.0.1:8000/mcp` (connexions locales uniquement).
3. Connectez votre assistant à cette adresse. Claude Code : `claude mcp add --transport http unreal http://127.0.0.1:8000/mcp`

Les outils se trouvent dans le toolset `GMClientProfilerToolset` (la recherche d’outils du moteur le liste sous `list_toolsets`) :

| Outil | Répond à |
|---|---|
| ListCaptures | Enregistrements, du plus récent au plus ancien (filtre par rôle : Editor, Game, Client, Server) |
| GetCaptureSummary | Chiffres clés (p50, p99, 1 % low, saccades) et corrections recommandées avec leurs preuves |
| GetHitchCauses | Causes classées par nombre de saccades expliquées et, pour chaque frame de saccade, le chemin d’appel jusqu’au scope qui a grossi |
| GetHotPaths | Par thread, les scopes au plus grand temps propre, l’arbre d’appels et le temps par type de travail |
| GetMetricTimeline | N’importe quelle métrique par frame (frame, threads, GPU, GC, chargements, PSO, mémoire) dans le temps |
| CompareCaptures | Avant/après par métrique, verdict de régression, avertissements si non comparables, page de comparaison |
| GetRecordingStatus, StartRecording, StopRecording | Enregistrer le Play In Editor (l’assistant demande avant d’enregistrer) |

Les chemins d’appel des saccades et les hot paths n’existent que pour les enregistrements avec une trace Unreal Insights.

Remarques :

- En lecture seule, sauf l’enregistrement : les outils lisent les rapports dans `Saved/Profiling/GMClientProfiler` et ne
  modifient rien d’autre.
- Le serveur MCP et son port appartiennent au plugin Model Context Protocol d’Unreal et ne tournent que si vous l’activez et
  le démarrez ; GM Client Profiler n’ouvre aucun port. Les rapports ne quittent votre machine que si votre assistant les envoie.
- Sous 5.8, le plugin dépend du plugin expérimental **Toolset Registry** du moteur, que l’éditeur active alors (avec Python
  Editor Script Plugin, Editor Scripting Utilities et File Sandbox). Pour les laisser désactivés, retirez les modules
  `GMClientProfilerCoreMCP` et `GMClientProfilerMCP` et l’entrée `ToolsetRegistry` de `GMClientProfiler.uplugin`.
- Éditeur uniquement, Windows uniquement. Les versions du plugin pour UE 5.4 à 5.7 ne contiennent pas ce toolset.

## Langues

Les menus de l’éditeur, la fenêtre du profileur et les notifications suivent la langue de l’éditeur. Incluses : anglais, coréen,
japonais, chinois simplifié, allemand et français. L’overlay en jeu utilise la même langue que les rapports, quelles que soient les
langues de votre jeu ; `gm.ClientProfiler.OverlayLanguage en` (ou `ko`) en choisit une. Chaque rapport HTML contient toutes ces langues
dans un seul fichier : les boutons en haut à droite passent de l’une à l’autre sans script, et le rapport s’ouvre dans la langue de celui
qui l’a écrit (la langue de l’éditeur dans l’éditeur, celle du système d’exploitation dans un jeu ou un serveur). Les fichiers CSV et
JSON sont toujours en anglais, pour que scripts et CI lisent partout les mêmes clés. Le plugin n’ajoute jamais de langue à la liste des
langues de votre jeu.

## Lire le rapport

Le rapport commence par un verdict d’une ligne (par exemple « Dans le budget » ou ce qui limite la frame), les valeurs clés et des liens
vers chaque partie, puis **Que faut-il améliorer en premier** (les trois conseils les plus importants en entier, le reste à un clic), le
graphique des frames et les saccades. Les longs tableaux (chaque canal, chaque réglage de l’exécution) viennent en dernier. Une valeur
du 1 % / 0.1 % le plus lent tirée de trop peu de frames (moins de 100 / 1000) est grisée et le signale. Ensuite :

- **Réglages de l’exécution** (vers la fin ; une ligne en haut dit si l’un a changé) : les réglages qui façonnent les valeurs, tels
  qu’ils étaient au début de la capture : limite de fréquence d’images, VSync, taille du viewport de jeu, screen percentage, résolution
  dynamique, méthode d’anticrénelage / d’upscaling, chaque groupe de scalabilité, méthode d’illumination globale et de réflexions,
  virtual shadow maps, Nanite, ray tracing. Les voisins inchangés ayant la même valeur partagent une ligne. Chaque changement pendant la
  capture est listé avec son heure et sa frame (la frame à la fin de laquelle il a été vu pour la première fois), et cité dans un
  avertissement en haut, car les valeurs d’avant et d’après un changement ne sont pas comparables.
  Une valeur qui se stabilise dans la première seconde d’une capture (un jeu qui applique ses propres réglages au démarrage) est sa
  valeur de départ. Un réglage pas encore disponible au début de la capture (pas encore de viewport de jeu ni de net driver) est listé
  avec la valeur qu’il avait quand il est devenu disponible, et cet instant ; devenir disponible ou indisponible ne compte pas comme un
  changement. Les upscalers tiers (DLSS, FSR, XeSS) ne sont pas listés : les variables de console de leurs plugins diffèrent selon les
  versions. Le résumé JSON contient la même liste sous `settings`, chacun avec un `id` stable (le nom de la variable de console).
- **Travail par frame** : temps de frame moins le temps où le moteur a attendu volontairement (limite de fréquence d’images ; VSync n’est
  pas séparé), comparé au budget tiré de `gm.ClientProfiler.TargetFPS` (60 par défaut). Montre combien de frames ont dépassé le budget et
  quelle unité (thread game, thread de rendu, thread RHI ou GPU) était la limite.
- **Saccades** : chaque frame plus longue que `HitchMultiplier` x budget, chacune avec l’unité qui a le plus augmenté au-dessus de sa
  valeur typique, en mots (« GPU : 76.6 ms de plus que d’habitude, signalé 4 frames plus tard »). Comme le moteur signale certaines unités
  quelques frames en retard, on peut ouvrir sous chaque saccade les valeurs de chaque unité sur autant de lignes que son retard mesuré :
  thread game à la ligne N de la saccade, threads de rendu et RHI N .. N+4, GPU N .. N+6. Puis le contexte juste après la saccade
  (garbage collection, chargements synchrones, flushes de chargement asynchrone, chargements de carte). Une saccade si proche de la fin de
  la capture que sa fenêtre n’était pas complète est marquée d’un `*`.
  Au-dessus du tableau, **Ce que les saccades avaient en commun** compte les saccades en jeu selon ce qui a été enregistré avec elles :
  des causes *mesurées* (temps de garbage collection dans la frame de la saccade, avec sa part du temps de ces saccades ; chargements de
  packages synchrones ; flushes de chargement asynchrone ; sur UE 5.8+, création lente de pipelines de shaders (PSO)) et des *pistes* qui
  tournaient seulement à ce moment-là (compilations PSO en cours, avec la part de toutes les autres frames où elles tournaient aussi ;
  chargement asynchrone), plus combien n’avaient rien d’enregistré, et quelle unité a le plus augmenté au-dessus de sa valeur typique.
  Une saccade compte dans chaque ligne qui s’applique ; les pistes sont à vérifier, pas des preuves. Le résumé JSON contient la même chose
  sous `hitchCauses` (identifiants stables).
  **Unreal Insights** : chaque saccade (et chaque marqueur) est aussi un signet dans une trace Insights enregistrée en même temps
  (`-trace=default`, ou `trace.start` dans la console). Le rapport dit combien de saccades sont en signets et dans quel fichier de trace
  (le nom de fichier seulement, jamais son dossier), pour ouvrir la trace et y sauter directement. Sans trace, il explique comment en
  enregistrer une.

  ![Hitches](../images/fr/client-report-hitches.png)

- **Où les frames étaient lentes** : la carte la plus jouée vue du dessus, découpée en cellules (environ 32 sur le plus long côté, au
  moins 1 m). Chaque cellule est colorée selon le travail par frame typique (valeur médiane) des frames rendues depuis là : la teinte dit
  comment il se situe par rapport au budget (jusqu’à 75 %, 100 %, 150 %, plus), la nuance où il se place entre la cellule la plus rapide
  et la plus lente de cette capture, si bien que les zones plus lentes ressortent même quand tout est dans le budget. Les saccades sont
  des points rouges, le parcours une ligne grise, et les cinq cellules les plus lentes sont listées avec des coordonnées à coller dans
  l’éditeur. Le temps d’une frame appartient à la frame qui précède la ligne où il est signalé, il est donc placé là où était la caméra
  pour cette frame. Nécessite un joueur local (pas sur un serveur dédié) ; les cellules de moins de 10 frames restent vides.
- **Enregistrer à nouveau dans les mêmes conditions** : les options de lancement qui enregistrent la même carte, à peu près aussi
  longtemps, avec les réglages de départ de cette capture et ce rapport comme référence (Enregistrer à nouveau dans la fenêtre du
  profileur les exécute pour ce projet). Les réglages qu’un jeu applique lui-même (son menu d’options, des réglages utilisateur
  enregistrés) peuvent les remplacer.
- **Ce que signifient ces termes** (à la fin) : chaque statistique et chaque terme du rapport en mots simples.
- **Marqueurs** : des étiquettes ajoutées avec `gm.ClientProfiler.Marker <texte>`.
- **Canaux** (replié) : moyenne, typique (P50), élevé (95 % des frames en dessous ou égales, P95), rarement élevé (99 %, P99) et
  maximum de chaque canal, avec ce qu’il mesure et la source moteur où il est lu.
- **Session entière** : tendances par tranche de temps sur toute l’exécution (y compris au-delà de l’historique en mémoire), par exemple
  la croissance de la mémoire par minute. Chaque ligne est ajustée sur le plus long intervalle sans chargement de carte (un chargement
  change la mémoire par palier, ce qui n’est pas une croissance) ; il faut au moins 2 minutes dans cet intervalle. Une croissance régulière
  (R² d’au moins 0.5 ; mémoire d’au moins 1 % et 4 Mo, temps de 5 % et 0.5 ms ; en hausse dans chaque quart de l’intervalle, pour que des
  paliers isolés ne comptent pas) est aussi montrée en haut du rapport sous la forme **... n’a cessé d’augmenter**.

Les chargements de carte, la période de chauffe (`-GMClientProfilerWarmup=<secondes>`) et les frames où le profileur a lui-même écrit un
rapport pendant l’enregistrement (le menu, `ExportHtml`) sont montrés mais exclus des valeurs de budget, de saccades et des plus basses.
Des signets Unreal Insights sont ajoutés aux saccades et aux marqueurs, pour ouvrir une trace enregistrée en même temps à ces frames.

## Canaux

| Canal | Ce que c’est | Source moteur |
| --- | --- | --- |
| Frame | Temps de frame réel, y compris l’attente d’un limiteur de fréquence d’images | `FApp::GetCurrentTime() - GetLastTime()`, la même valeur brute que `stat unit` Frame |
| Frame (work) | Frame moins l’attente volontaire du moteur | Frame - `FApp::GetIdleTime()` |
| Idle (limiter) | Temps passé à dormir pour `t.MaxFPS` ou un pas de temps fixe | `FApp::GetIdleTime()` |
| Game thread | Temps de travail du thread game | `GGameThreadTime` (`stat unit` Game) |
| Render thread | Temps de travail du thread de rendu | `GRenderThreadTime` (`stat unit` Draw) |
| RHI thread | Temps de travail du thread RHI (quand un thread RHI séparé tourne) | `GRHIThreadTime` (`stat unit` RHIT) |
| GPU | Temps de travail du GPU de chaque frame GPU, chaque frame exactement une fois et dans l’ordre | L’historique des temps de frame GPU du moteur, les valeurs derrière `stat unit` GPU |
| Draw calls / Primitives | Draw calls et triangles d’une frame récente | `GNumDrawCallsRHI` / `GNumPrimitivesDrawnRHI` (CSV `RHI/DrawCalls`) |
| Dynamic resolution | Screen percentage principal de la frame (seulement quand la résolution dynamique est active) | Même appel et même point que CSV `DynamicResolutionPercentage` |
| Memory (physical / committed), System memory free | Working set et mémoire engagée du processus, mémoire physique libre | L’instantané mémoire par frame du moteur |
| GC, Sync package loads, Async load flushes, Map load | Temps de garbage collection et événements de chargement dans la frame | Délégués du moteur |
| PSO compiles in progress | Pipelines de shaders (PSO) en compilation ou en attente en arrière-plan : précache PSO et caches de pipelines enregistrés | `PipelineStateCache::NumActivePrecacheRequests()` + `GetNumActivePipelinePrecompileTasks()` |
| Slow PSO creations | PSO dont le moteur de rendu avait besoin tout de suite et qui ont pris plus de `r.PSO.RuntimeCreationHitchThreshold` (20 ms). UE 5.8+ ; les moteurs plus anciens gardent ce compteur privé, il est donc affiché comme non mesuré | `PipelineStateCache::GetPSORuntimeCreationStats()` (CSV `PSO/GraphicsPSOHitch` + `PSO/ComputePSOHitch`) |
| Camera X / Y / Z | Position de la caméra à la fin de la frame (cm), dans le CSV et pour « Où les frames étaient lentes » ; pas de statistiques | Premier joueur local : camera manager, sinon pawn, sinon point de vue |
| Profiler overhead | Temps passé par le profileur lui-même dans la frame (typiquement bien en dessous de 0.05 ms) | Mesuré autour de son propre échantillonnage |

Le moteur produit plusieurs de ces valeurs de façon asynchrone, donc une ligne les montre pour une frame antérieure. Mesuré avec des
pics de charge d’une frame sur UE 5.6 et 5.8 : threads de rendu et RHI 2-4 frames, draw calls et primitives 3-4 frames, GPU environ
5 frames (4-6), et 1-3 frames pour le coût GPU d’une saccade causée par le GPU. `stat unit` et `stat RHI` ont le même retard ; les
moyennes et les valeurs typiques / élevées ne sont pas affectées, et le tableau des saccades regarde assez loin pour chaque unité.
La résolution dynamique est écrite dans la ligne de la frame pour laquelle elle a été choisie, comme le fait le CSV du moteur.

## Commandes et variables de console

| Commande | |
| --- | --- |
| `gm.ClientProfiler.Start` | Démarrer l’enregistrement de chaque frame |
| `gm.ClientProfiler.Stop` | Arrêter et écrire le rapport HTML |
| `gm.ClientProfiler.Menu` | Ouvrir ou fermer le menu dans le jeu |
| `gm.ClientProfiler.Report [frames]` | Écrire les statistiques de chaque canal dans le log |
| `gm.ClientProfiler.ExportHtml [path]` / `ExportCsv [path]` | Écrire le rapport / chaque frame stockée |
| `gm.ClientProfiler.Marker <text>` | Ajouter un marqueur étiqueté à cette frame |
| `gm.ClientProfiler.Experiment [gpu\|cpu\|all]` / `ExperimentCancel` | Vérifier ce qui coûte le temps ici en désactivant des choses (plus haut) / l’arrêter |
| `gm.ClientProfiler.CaptureName <text>` | Nommer les prochains rapports (aussi `-GMClientProfilerName=<text>`) |

| Variable | Défaut | |
| --- | --- | --- |
| `gm.ClientProfiler.TargetFPS` | 60 | Fréquence d’images cible dont vient le budget (30, 60, 90, 120, ...) |
| `gm.ClientProfiler.HitchMultiplier` | 2 | Une frame plus longue que ce multiple du budget est une saccade |
| `gm.ClientProfiler.WarmupSeconds` | 0 | Secondes au début exclues des valeurs de budget et de saccades |
| `gm.ClientProfiler.BufferFrames` | 216000 | Nombre maximal de frames couvertes par un rapport, les plus récentes gardées (une heure à 60 fps ; les plus anciennes comptent encore dans Session entière). La mémoire croît avec la capture : (canaux + 2) x 8 octets par frame, environ 45 Mo pour une heure à 60 fps |
| `gm.ClientProfiler.Overlay` | 0 | 0 désactivé, 1 compact, 2 détaillé. L’activer démarre l’enregistrement si rien n’enregistre ; une capture arrêtée ensuite reste arrêtée |
| `gm.ClientProfiler.MenuKey` / `RecordKey` | Ctrl+F12 / Ctrl+Shift+F12 | Raccourcis : le menu ; démarrer / arrêter et enregistrer |
| `gm.ClientProfiler.OverlayKey` / `OverlayReportKey` | (aucun) | Raccourcis : faire défiler l’overlay ; enregistrer un rapport sans arrêter |
| `gm.ClientProfiler.CornerButton` | -1 | Le bouton du coin : -1 = dans les jeux non lancés sans surveillance, 0 = jamais, 1 = aussi en jeu dans l’éditeur |
| `gm.ClientProfiler.OverlayScale` | 1 | Taille de l’overlay en plus de l’échelle d’UI du jeu (0.5-4). À 1, son texte n’est jamais dessiné plus petit qu’en pixels 1:1 et ne dépasse jamais le viewport |
| `gm.ClientProfiler.OverlayLanguage` | (vide) | Langue de l’overlay (`en`, `ko`) ; vide = la même que les rapports |
| `gm.ClientProfiler.HitchScreenshots` | 0 | 1 = capture d’écran après chaque saccade (au plus une toutes les 5 s, 50 par session) |
| `gm.ClientProfiler.Insights` | 1 | 1 = enregistrer une trace Unreal Insights avec chaque capture et la lire pour le rapport ; 0 = pas de trace |
| `gm.ClientProfiler.InsightsChannels` / `InsightsExtra` | cpu,gpu,frame,log,bookmark,region / (vide) | Ce que la trace enregistre |
| `gm.ClientProfiler.InsightsMaxMB` / `InsightsMaxSeconds` | 2048 / 0 | La trace s’arrête à cette taille / durée (0 = pas de limite) |
| `gm.ClientProfiler.InsightsNamedEvents` | 0 | 1 = enregistrer aussi chaque stat scope comme named event |
| `gm.ClientProfiler.InsightsPartMB` | 0 | Trace en parties : 0 = seulement quand la mémoire libre ne permettrait pas de lire une trace entière, -1 = toujours un seul fichier, N = parties de N Mo |
| `gm.ClientProfiler.RecordPIE` | 0 | Comme Enregistrer chaque session de jeu |
| `gm.ClientProfiler.AutoReportOnExit` | 1 | Écrire les frames non rapportées quand le processus se termine |

## Ligne de commande et CI

| Option | |
| --- | --- |
| `-GMClientProfiler` | Démarrer l’enregistrement au lancement |
| `-GMClientProfilerReportAfter=<seconds>` | Écrire le rapport ce nombre de secondes après le démarrage (implique l’enregistrement) |
| `-GMClientProfilerQuit` | Quitter après ce rapport |
| `-GMClientProfilerCI` | Écrire aussi un résumé JSON et le juger ; avec `-Quit`, le code de sortie est 0 (réussite) ou 1 (échec) |
| | Avec `-Quit`, le code de sortie 2 signifie qu’un fichier de rapport n’a pas pu être écrit (pas de résultat) |
| `-GMClientProfilerMaxOverBudget=<percent>` | Limite CI pour les frames au-delà du budget (5 par défaut) |
| `-GMClientProfilerMaxHitches=<count>` | Limite CI pour les saccades (0 par défaut) |
| `-GMClientProfilerBaseline=<report .json or .html>` | Comparer avec un rapport antérieur ; en mode CI, une régression fait échouer l’exécution |
| `-GMClientProfilerMaxRegression=<percent>` | De combien une valeur vérifiée peut être pire que la référence (10 par défaut) |
| `-GMClientProfilerMaxMemoryGrowth=<MB per minute>` | CI : échouer quand la mémoire continue de croître plus vite que cela (il faut 2 minutes de jeu sans chargement de carte, sinon l’exécution échoue comme non vérifiée) |
| `-GMClientProfilerWarmup=<seconds>` | Exclure les premières secondes du jugement |
| `-GMClientProfilerInsights[=<channels>]` | Enregistrer une trace Unreal Insights avec la capture (`=0` : aucune ; aussi `InsightsMaxMB=`, `InsightsMaxSeconds=`, `InsightsNamedEvents=`) |
| `-GMClientProfilerExperiment=<gpu\|cpu\|all>` | Lancer la vérification de ce qui coûte le temps (`ExperimentAfter=<s>`, 10 par défaut ; avec `-GMClientProfilerQuit`, quitter une fois sa page écrite) |
| `-GMClientProfilerOverlay=<1|2>` | Afficher l’overlay dès le début |
| `-GMClientProfilerMenu` / `-GMClientProfilerCornerButton=<0|1>` | Ouvrir le menu au démarrage / masquer ou afficher le bouton du coin |
| `-GMClientProfilerScreenshot` | Enregistrer une capture d’écran moteur de la fenêtre du jeu avec le rapport |

Exemple de barrière de performance dans un pipeline de build :

```
UnrealEditor.exe MyGame.uproject /Game/Maps/Benchmark -game -GMClientProfilerReportAfter=120 ^
  -GMClientProfilerQuit -GMClientProfilerCI -GMClientProfilerWarmup=15 -GMClientProfilerMaxOverBudget=2
```

`-CI`, `-Max*` et `-Quit` ont besoin de `-ReportAfter` ; sans lui, ils sont ignorés et le log le dit.

En mode CI, la dernière ligne du profileur dans le log dit tout, par exemple
`[GM Client Profiler] FAIL: 7.20% of frames over budget (max 5.00%) | report: C:\...\20260101_...html`.

Avec `-Quit`, le rapport est écrit d’abord, puis le moteur s’arrête. Sur une machine dont le cache de shaders du pilote est encore vide
pour le jeu (un premier lancement), le moteur termine chaque PSO qu’il précache encore avant la fin du processus, ce qui peut prendre des
minutes ; il le fait aussi sans ce plugin. Le log dit combien il en reste. Donnez assez de temps à une étape de CI, ou lancez le jeu une
fois avant.

### Comparer avec une référence

Chaque rapport écrit son résumé JSON à côté, donc n’importe quel rapport antérieur peut servir de référence. Définissez-la avec
`-GMClientProfilerBaseline=<chemin>`, `gm.ClientProfiler.Baseline <chemin>`, ou **Définir comme référence** dans la fenêtre du profileur
(mémorisé pour le projet). Chaque nouveau rapport a alors une section **Comparaison avec la référence**, et le JSON un objet `baseline`.
Les valeurs n’utilisent que les lignes de jeu (chargements de carte, chauffe et écritures de rapport exclus) ; plus bas est mieux :

| Valeur | Vérifiée |
| --- | --- |
| Travail par frame, typique (médiane) | oui |
| Temps de frame, 99 % en dessous (P99) | oui |
| 1 % des frames les plus lentes, moyenne (1% low) | oui |
| Saccades par minute de jeu | oui, quand elles ont augmenté d’au moins 0.5 par minute **et** que l’exécution a eu au moins 3 saccades de plus que ce que prévoit le taux de la référence (pour qu’une ou deux saccades dans une exécution courte ne la fassent pas échouer) |
| Frames au-delà du budget | affichées seulement (une part ; les petites exécutions varient beaucoup) |

Une valeur vérifiée pire de plus de `MaxRegression` pour cent (10 par défaut) est une régression ; en mode CI, elle fait échouer
l’exécution (code de sortie 1), tout comme une référence illisible. La section liste aussi ce qui diffère entre les deux exécutions
(carte, build, moteur, budget, réglages de l’exécution au départ, réglages changés pendant une exécution), car une telle comparaison peut
être injuste. **Comparer à la référence** compare le rapport affiché à la référence ; **Comparer les deux sélectionnés** compare deux
rapports écrits quelconques. La comparaison trace aussi le travail par frame des deux exécutions, chaque frame de jeu triée de la plus
rapide à la plus lente. Utilisez la même carte, le même parcours et la même durée pour les deux : les exécutions courtes sont bruitées,
donnez donc assez de temps de jeu à la barrière.

## Marqueurs depuis le code du jeu

Le plugin ne fait pas partie des builds Shipping, donc le code du jeu ne doit pas être lié directement à lui. Un marqueur via la console
fonctionne dans toutes les configurations sans dépendance de module (en Shipping, la commande n’existe tout simplement pas) :

```cpp
#include "HAL/IConsoleManager.h"

#if !UE_BUILD_SHIPPING
IConsoleManager::Get().ProcessUserConsoleInput(TEXT("gm.ClientProfiler.Marker Boss fight starts"), *GLog, nullptr);
#endif
```

## Précision

Le plugin n’estime rien : il lit les propres valeurs du moteur à l’endroit où le moteur les produit.
Il a été comparé frame par frame au profileur CSV du moteur lancé dans la même session, sur un niveau vide, une scène de stress avec des
milliers d’objets à l’écran, et du vrai jeu dans Lyra (5.8, et 5.6 empaqueté avec le moteur de l’Epic Games Launcher) :

- Temps des threads game, rendu et RHI, et mémoire : valeurs identiques dans la même frame.
- Draw calls et primitives : chaque ligne égale une valeur que le CSV du moteur a enregistrée à 0-4 lignes près (les deux lisent le même
  compteur publié de façon asynchrone, à des moments différents).
- GPU : chaque frame GPU enregistrée une fois, dans l’ordre, vérifiée avec un lecteur indépendant de l’historique des frames GPU du moteur.
  (Le CSV propre au moteur relit une seule valeur par frame, il répète donc certaines frames GPU et en manque d’autres ; sur 5.6, il peut
  aussi écrire 0 draw call pour une frame.)
- Temps de frame : typiquement à quelques microsecondes du propre minuteur de frame du profileur CSV (Lyra 5.6 empaqueté en jeu : médiane
  8 us, 98 % des frames à moins de 0.1 ms), sans dérive sur une session. Les deux minuteurs découpent les frames à des points légèrement
  différents, donc une frame voisine d’une saccade peut échanger quelques millisecondes avec sa voisine ; la somme cumulée reste à moins de 1 ms.
- DirectX 11 et Vulkan aussi bien que DirectX 12 (jeu de l’éditeur 5.8 et un jeu Lyra 5.6 empaqueté) : threads game, rendu et RHI,
  mémoire et draw calls comme ci-dessus ; chaque frame GPU une fois et dans l’ordre (16977 sur 16977 sous DirectX 11, 6275 sur 6275 sous Vulkan).
- Ce qui a pris le temps : les temps des passes GPU donnent ensemble le temps GPU du rapport (5.55 contre 5.60 ms en 5.8, 7.85 contre
  7.93 ms en 5.6 avec Lumen en calcul asynchrone). Des problèmes connus créés exprès sont nommés : un tick d’acteur de 25 ms (chaque
  saccade qu’il cause lui est attribuée), la garbage collection, une classe d’acteur qui remplit la bande passante
  (`Tools/check_recommendations.ps1`). La vérification donne la même réponse par l’autre côté : désactiver les ticks de cet acteur fait
  gagner 25.3 ms, et désactiver les nuages fait gagner ce que la trace a mesuré pour leur passe (1.34 contre 1.32 ms) (`Tools/check_experiment.ps1`).

## Limites

- Problème du moteur UE 5.8 : un jeu, client ou serveur Development ou Test empaqueté qui a enregistré le canal Unreal Insights `cpu` se
  termine avec le code de sortie 777003 au lieu de 0 à sa fermeture, après un arrêt normal avec tous les fichiers écrits (une vérification
  du moteur sur les tampons de trace par thread pendant les destructeurs globaux ; le `-trace=cpu` propre au moteur fait de même ; vérifié
  sur 5.8.4, pas sur 5.6.1). Quand ce profileur a activé le canal, le processus se termine plutôt avec son propre code après l’arrêt du
  moteur : 0, ou avec `-GMClientProfilerQuit` en mode CI 1 / 2. Une trace lancée par quelqu’un d’autre (`-trace=cpu`) se termine toujours
  avec 777003 ; le profileur ne change pas la sortie des processus qu’il n’a pas tracés (ni des commandlets).
- La lecture de la trace nomme les scopes que le moteur enregistre : un coût à l’intérieur d’un scope sans scope propre (une longue
  fonction Blueprint appelée depuis un tick) apparaît comme ce tick ; `InsightsNamedEvents` ajoute chaque stat scope (plus de détail,
  plus de coût). Une trace s’arrête à `InsightsMaxMB` (2048 Mo, quelques minutes de jeu) : les saccades après cela disent « pas dans la
  trace ». Lire une trace demande une mémoire libre d’environ 8 à 9 fois sa taille (mesuré : une trace de 1346 Mo a pris 10.7 Go pendant
  sa lecture, libérés ensuite) ; avec moins de mémoire libre au départ, la trace est écrite en parties (voir Unreal Insights), et si même
  une partie ne peut pas être lue alors, elle n’est pas lue et le rapport le dit (la rouvrir dans la fenêtre du profileur réessaie).
- Pendant la lecture d’une trace, le log `LogTraceServices` du moteur est rendu muet (UE 5.6 consigne comme erreurs des horodatages GPU
  désordonnés de quelques microsecondes et les corrige lui-même ; un pipeline qui échoue sur les erreurs de log échouerait à chaque
  capture). Il est remis à son niveau de démarrage ensuite.
- La vérification désactive des choses dans le jeu en cours : une fonctionnalité dont dépend autre chose (nuages et atmosphère du ciel)
  montre les deux coûts, et la logique du jeu peut se comporter différemment tant que des ticks sont désactivés.
- L’attente VSync est incluse dans Frame, pas affichée séparément.
- Les temps des threads de rendu et RHI (comme dans `stat unit`) contiennent encore le temps que ces threads ont attendu le GPU. Le
  verdict et les conseils vérifient donc le GPU, puis le thread RHI, avant les threads qui les alimentent ; confirmez une limite GPU en
  baissant `r.ScreenPercentage` un instant.
- DirectX 11 : le moteur mesure le GPU de la fin d’une frame à la fin de la suivante (temps d’inactivité inclus), et le pilote retient
  les threads de rendu et RHI tant que le GPU est en retard, si bien que les trois durent à peu près autant que la frame, quoi qui la
  limite (mesuré en 5.8 avec une charge sur chacun tour à tour ; 5.6 mesure le GPU de la même façon). Le temps du thread game reste exact.
  Le verdict dit alors « thread de rendu, thread RHI ou GPU » plutôt que d’en deviner un, et une saccade n’est jamais attribuée à l’un des
  trois sur la base de ces temps. Avec la trace (activée par défaut), le rapport trouve alors lequel : les passes du GPU dans la trace sont
  son vrai travail (sans le temps où il était inactif ou attendait au present), et une fois le GPU écarté, les temps des threads de rendu
  et RHI ne contiennent plus ses attentes. Mesuré avec une charge sur chacun tour à tour (5.8) : la trace a correctement nommé le thread de
  rendu, le thread RHI et le GPU ; les passes du GPU totalisaient 9.8-12.1 ms là où DirectX 12 mesurait 9.2-10.1 ms de travail GPU dans la
  même scène. Sans trace, les conseils expliquent comment le savoir (DirectX 12, ou `r.ScreenPercentage`). Les valeurs elles-mêmes restent
  égales à celles de `stat unit`.
- Vulkan : dans certaines frames, le moteur ne publie pas de nouveau temps du thread de rendu (vu dans environ un quart des frames pendant
  la compilation de pipelines) ; ces lignes restent vides au lieu de répéter la dernière valeur.
- Avec GM Net Profiler installé aussi, le canal Profiler overhead de chaque produit ne montre que son propre coût ; le total est la somme
  (mesuré dans Lyra 5.8 : environ 7 + 6 us par frame). Les deux lisent des valeurs de frame identiques.
- UE 5.4 et 5.5 : la trace de ces moteurs n’a pas de passes GPU, donc *Ce qui a pris le temps* ne montre pas de partie GPU, et sous
  DirectX 11 le côté rendu n’est pas séparé du GPU (le rapport indique *non mesuré*). Sous Vulkan, ces moteurs ne publient un temps GPU
  que dans quelques frames ; le rapport montre alors le GPU comme non mesuré et dit quoi essayer (`-dx12` ; sur 5.4 aussi
  `r.Vulkan.UseCmdBufferTimingForGPUTime=1`).
- Pas de données sur un serveur dédié ni avec `-nullrhi` pour les canaux de rendu (le moteur ne les calcule que lorsqu’il dessine un
  viewport). Utilisez GM Net Profiler sur les serveurs.
