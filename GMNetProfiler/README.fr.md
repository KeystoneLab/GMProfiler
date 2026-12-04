# GM Net Profiler

[English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh-Hans.md) · [Deutsch](README.de.md) · **Français**

> **À propos de la traduction :** cette page est une traduction de l’original anglais et n’a pas encore été relue par un locuteur natif. Si quelque chose sonne mal ou semble faux, c’est l’[original anglais](README.md) qui fait foi. Signalez-le dans les [Issues](https://github.com/KeystoneLab/GMProfiler/issues) et nous le corrigerons.

Coût du tick serveur et trafic réseau pour les jeux multijoueur Unreal Engine : le world tick découpé en réception réseau, tick des
acteurs et envoi réseau, octets et paquets par frame, perte de paquets, aller-retour, et quelles connexions ont épuisé leur bande passante.
Enregistré à chaque frame sur le serveur (ou le client) et écrit dans un rapport HTML. Aucune configuration, aucun compte, aucun port en plus.

![A listen server with two clients, the overlay on the server's window](../images/fr/net-overlay.png)
<sub>Scène : Lyra Starter Game, un projet d’exemple d’Epic Games (non inclus).</sub>

Chaque valeur est lue depuis les compteurs propres au moteur (`UNetDriver`, `UNetConnection`, délégués du world tick) et a été vérifiée
en comparant ce qu’un côté a envoyé et ce que l’autre a reçu (voir [Précision](#précision)).

- Moteurs : Unreal Engine 5.4 à 5.8, serveurs et clients Windows (Win64). Vérifié sur 5.6.1 et 5.8.4 (ci-dessous), et sur 5.4, 5.5 et 5.7
  avec un serveur et un client lancés depuis l’éditeur. Réplication générique ; aucune dépendance à un système réseau particulier.
  - Serveur dédié empaqueté (`<Game>Server.exe`) : testé sur 5.8.4.
  - Linux : seul un **serveur dédié** empaqueté en **5.8.4** a été testé (Ubuntu 26.04 sous WSL 2, clients Windows). Les clients de jeu
    Linux et les serveurs Linux d’autres versions du moteur n’ont pas été testés. Un serveur empaqueté ne lit pas sa propre trace ; copiez
    le dossier du rapport sous Windows et ouvrez le rapport dans l’éditeur (le rapport le dit).
  - Sur 5.6.1 : serveur dédié lancé depuis les binaires de l’éditeur (`UnrealEditor <Project>.uproject <Map> -server`) et serveur d’écoute
    empaqueté. Un serveur dédié empaqueté n’y est pas compilé : il faut pour cela un moteur compilé depuis les sources (voir ci-dessous).
- Outil de développement uniquement : exclu des builds Shipping. Il n’ouvre aucun port et n’envoie rien nulle part ; un serveur dédié
  enregistre localement et écrit son rapport sur le disque.
- Fonctionne avec GM Client Profiler (préfixe de console, raccourcis et coin d’overlay différents).
- UE 5.8 et plus : les assistants IA (Claude, Cursor, tout client MCP) peuvent lire vos enregistrements et estimer le coût mensuel de vos serveurs : voir [Assistants IA (MCP, UE 5.8+)](#assistants-ia-mcp-ue-58).

## Votre premier rapport en cinq minutes

### Dans l’éditeur (serveur d’écoute ou client, en jeu dans l’éditeur)

1. Installez-le depuis Fab, ouvrez votre projet, activez **GM Net Profiler** dans **Édition > Plugins** et redémarrez l’éditeur
   (ou copiez le dossier `GMNetProfiler` dans le dossier `Plugins` de votre projet). Un bouton **Net** apparaît à côté de **Jouer**.
2. Cliquez sur **Net** (ou **Outils > GM Net Profiler > Ouvrir la fenêtre du profileur**).

   ![The profiler window](../images/fr/net-window.png)

3. Réglez les options de jeu sur un mode réseau (par exemple **Jouer en tant que serveur d’écoute** avec 2 joueurs ou plus), cliquez sur
   **Démarrer le profilage**, puis **Jouer**. En PIE à processus unique, il ne suit que le monde du serveur ; son overlay (en haut à droite)
   est sur la fenêtre du serveur.
4. Arrêtez de jouer et cliquez sur **Arrêter et écrire le rapport**. Le rapport apparaît dans la fenêtre : si le tick du serveur tient dans
   son budget, ce qu’ajoute chaque joueur, combien est envoyé par joueur, et quoi faire en premier.

   ![The report in the profiler window](../images/fr/net-report.png)
   <sub>Scène : Lyra Starter Game (non inclus). Mesuré dans l’éditeur ; pour les chiffres définitifs, utilisez un build Development empaqueté.</sub>

### Sur un serveur dédié

Ajoutez `-GMNetProfilerReportAfter=300 -GMNetProfilerQuit` à la ligne de commande du serveur. Il enregistre cinq minutes, écrit le rapport
dans `<Project>/Saved/Profiling/GMNetProfiler/Captures/<heure>_..._<processus>/` (un dossier par enregistrement, avec sa trace) et quitte. Retirez `-Quit` pour garder le serveur en marche ; `-GMNetProfiler` seul
enregistre jusqu’à ce que vous écriviez un rapport. Ouvrez le rapport dans la fenêtre du profileur de l’éditeur (elle liste les rapports
des serveurs lancés depuis le même projet avec `-server`, des builds dans `Saved/StagedBuilds` et des dossiers ajoutés avec
**Ajouter un build empaqueté...**).

Un serveur dédié empaqueté est une cible Server, qu’Unreal Engine ne compile qu’avec un moteur compilé depuis les sources (le moteur de
l’Epic Games Launcher ne le peut pas) : copiez le dossier `GMNetProfiler` dans le dossier `Plugins` de votre projet et empaquetez le
serveur avec ce moteur. Sans un tel moteur, lancez le serveur depuis les binaires de l’éditeur avec `-server` (mêmes options) : ses
valeurs de trafic correspondent à celles d’un serveur empaqueté, ses temps CPU sont plus élevés (voir [Précision](#précision)).

### Autres façons

**Enregistrer chaque session de jeu** dans la fenêtre du profileur, **Ctrl+Maj+F11** en jouant pour démarrer l’enregistrement ou pour
arrêter et enregistrer, **Ctrl+F11** pour le menu dans le jeu, et `gm.NetProfiler.Start` / `gm.NetProfiler.Stop` dans la console.
Si un serveur s’arrête normalement avec des frames pas encore rapportées, le rapport est écrit d’abord.
Nommez les captures avec `-GMNetProfilerName=<texte>` ou `gm.NetProfiler.CaptureName`. La fenêtre du profileur (liste avec carte, durée et
saccades, notes, Enregistrer à nouveau, comparer deux rapports, un zip à partager, supprimer) fonctionne comme dans
[GM Client Profiler](../GMClientProfiler/README.fr.md#la-fenêtre-du-profileur).

![The network part of a report](../images/fr/net-report-network.png)
<sub>Scène : Lyra Starter Game (non inclus).</sub>

## Dans un jeu empaqueté

Fonctionne dans toutes les configurations sauf Shipping (Debug, DebugGame, Development, Test). Rien à configurer :

- Un **petit bouton dans un coin** du jeu indique que ce build peut être mesuré, s’il enregistre et quelle touche ouvre le menu. Il
  n’apparaît pas en jeu dans l’éditeur ni dans les exécutions avec `-unattended`. Un serveur dédié n’a pas d’écran : utilisez sa ligne de
  commande (plus haut).
- **Ctrl+F11** ouvre le **menu** (ou cliquez sur le bouton du coin quand le jeu affiche la souris) : démarrer et arrêter l’enregistrement,
  enregistrer un rapport, ajouter un repère, chiffres à l’écran, fréquence d’images cible, Unreal Insights, ouvrir le rapport le plus
  récent ou son dossier. Cliquez, ou appuyez sur le numéro devant une ligne ; Échap le ferme. Le jeu continue ; tant que le menu est
  ouvert la souris lui appartient, ensuite elle revient au jeu comme avant.
- **Ctrl+Maj+F11** démarre l’enregistrement, ou l’arrête et enregistre le rapport, sans le menu.
- **Enregistrer à chaque lancement de ce jeu** dans le menu : il suffit ensuite de lancer le jeu. Le fermer normalement enregistre le
  rapport. Ce que règle le menu est gardé dans `Options.ini`, dans le dossier qui contient `Captures/`.
- En ligne de commande : `-GMNetProfiler` enregistre dès le démarrage, `-GMNetProfilerReportAfter=60 -GMNetProfilerQuit` enregistre 60 s
  puis quitte, `-GMNetProfilerMenu` ouvre le menu, `-GMNetProfilerCornerButton=0` masque le bouton (`=1` l’affiche partout).

Les rapports sont dans le dossier propre au jeu empaqueté : `<package>/<Game>/Saved/Profiling/GMNetProfiler/`. La fenêtre du profileur
dans l’éditeur liste ceux des builds dans `Saved/StagedBuilds` du projet ; pour tout autre emplacement, utilisez-y
**Ajouter un build empaqueté...**.

## En un coup d’œil

Le début de chaque rapport répond à trois questions avant tout tableau : **est-ce que ça va, où ça coince, et quoi faire en premier**.
Sur un serveur dédié, il parle de ticks et du budget de tick, pas de frames et de fps.

- **L’état en un mot et une phrase** : *Marge confortable*, *Parfois au-delà* ou *Au-delà du budget*, avec le travail de tick typique par
  rapport au budget de tick sous forme de barre (« Travail de tick typique 4.4 ms sur un budget de tick de 33.3 ms (30 Hz) : 13 % »).
- **Le chemin** : les questions que pose un développeur expérimenté, avec la réponse donnée par cette capture mise en évidence et les
  réponses qu’elle n’a pas données en petit : *Les ticks tiennent-ils dans le budget ?* &rarr; *Quelle marge reste-t-il ?* ou *Comment les
  ticks dépassent-ils ?* &rarr; *Que faire d’abord ?* (un lien vers ce conseil).
- **Les valeurs qui comptent le plus** : travail de tick typique, le 1 % des ticks le plus lent, la part au-delà du budget, les saccades,
  et à partir des données propres au serveur, **ce qu’ajoute chaque joueur** au world tick (avec une estimation du nombre de joueurs qui
  tiennent dans le budget : une droite depuis le plus grand nombre de joueurs mesuré, affichée seulement à partir de 2 joueurs mesurés et
  seulement jusqu’à 4 fois ce qui a été mesuré), **envoyé par joueur**, et le **travail que personne ne voit** (plus bas). Toutes les autres
  valeurs du résumé sont à un clic.

![At a glance](../images/fr/net-report-glance.png)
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
- **Objets répliqués par connexion** (partie réseau de la trace) : pour chaque connexion, quelles classes et quels objets précis ont rempli
  les données envoyées (un acteur compte avec ses composants et sous-objets), et ce qui a rempli la seconde la plus chargée. La trace compte
  le contenu des paquets ; les nombres d’octets du moteur dans la section Réseau incluent aussi l’en-tête UDP/IP de chaque paquet.

Les noms sont les propres noms de scopes du moteur : fonctions, passes de rendu, et ticks d’acteurs et de composants par nom d’objet sans
son numéro (`BP_Enemy_C` pour `BP_Enemy_C_3`). Dans l’éditeur, le rapport se met à jour tout seul ; un jeu empaqueté ne peut pas lire les
traces, donc son rapport le dit et la trace est lue quand ce rapport est ouvert dans la fenêtre du profileur de l’éditeur (avec son
`.utrace` à côté). Désactivez la trace (`gm.NetProfiler.Insights 0`, `-GMNetProfilerInsights=0`, ou la case à cocher) si seules les
valeurs de frame comptent : elle ajoute quelques pour cent de travail à chaque frame et écrit quelques Mo par seconde. Le résumé JSON
contient la même chose sous `causes`.

## Travail du serveur que personne ne voit

Un serveur dédié n’a ni écran ni son. Le moteur y saute déjà ce qui est lancé par les fonctions habituelles : sons (`UGameplayStatics`),
systèmes Niagara et Cascade créés via leurs bibliothèques, activation Niagara, mises à jour Cascade, cloth, composants widget et physique
des skeletal meshes (chacun sauf si un réglage le réactive). Ce qui tourne quand même, et ce que montre la section **Travail du serveur
que personne ne voit** (mondes de serveur dédié uniquement) :

- **Animation** : les skeletal meshes dont le serveur a fait tourner l’animation, comptés exactement juste après le tick des acteurs
  (`PoseTickedThisFrame`), par classe d’acteur et composant, avec leur `Visibility Based Anim Tick Option` :
  `AlwaysTickPoseAndRefreshBones` anime et calcule chaque os à chaque tick, `AlwaysTickPose` (le défaut de chaque `ACharacter`) anime à
  chaque tick, `OnlyTickMontages...` seulement pendant qu’un montage joue, `OnlyTickPoseWhenRendered` jamais sur un serveur. Mesuré dans
  Lyra 5.8 (serveur dédié empaqueté, L_Expanse) : l’animation a pris environ 1.2 ms du thread game du serveur par tick, environ 28 % de
  son travail. Gardez-la là où le serveur a besoin de la pose (tests de touche contre les os, sockets de gameplay, root motion du graphe
  d’animation, notifies qui pilotent le gameplay).
- **Composants d’effets et de son** (Niagara, Cascade, audio, decals, widgets) dans le monde du serveur : combien existaient et tickaient,
  les systèmes Cascade mis à jour sur le serveur (`bUpdateOnDedicatedServer`), et combien ont été **créés** pendant l’enregistrement, par
  classe d’acteur propriétaire : le moteur jette ce qu’ils montreraient ou joueraient, mais les créer et la logique autour coûtent quand
  même. Un RPC multicast s’exécute aussi sur le serveur.
- **Acteurs créés sur le serveur**, par classe ; une classe qui ne se réplique pas mais porte des composants d’effets ou de son est
  signalée (probablement un effet dont seuls les clients ont besoin).
- **Assets dans la mémoire du serveur** au moment où le rapport est écrit : sons, textures, systèmes Niagara et Cascade, nombre et taille.
  Un serveur empaqueté sans graphismes ni audio ne charge pas leurs données, donc leur taille est généralement proche de 0 ; dans
  l’éditeur, les propres assets de l’éditeur sont inclus.

Chaque constat devient un conseil (*à vérifier*) avec quoi changer et quand le garder ; avec une trace, le conseil dit aussi combien de
temps ce type de travail a pris par tick. Le tour d’inspection tourne toutes les 2 s juste après le tick des acteurs du serveur et se
mesure lui-même (environ 0.05 ms par passage dans les tests) ; les composants d’effets sont comptés par un écouteur de création d’objets
installé seulement pendant une capture. Le résumé JSON contient la même chose sous `serverWork`.

## Vérifier ce qui coûte le temps ici

**Vérifier ce qui coûte le temps ici** dans la fenêtre du profileur (en jouant ; ou `gm.NetProfiler.Experiment` dans la console d’un jeu)
mesure en désactivant les choses une par une, là où vous vous trouvez :

- **GPU**, jeu en pause pour que l’image reste la même : demi-résolution, ombres dynamiques, illumination globale et réflexions Lumen
  (si utilisées), translucidité, post-traitement, brouillard, nuages, atmosphère du ciel, particules, skeletal meshes, static meshes,
  paysage, feuillage, occlusion ambiante, decals, réflexions en espace écran.
- **Thread game**, jeu en marche : les ticks des classes d’acteurs qui tickent le plus souvent (pawns contrôlés par le joueur,
  contrôleurs et acteurs du framework de jeu restent actifs), puis ceux des classes de composants les plus courantes.

Chaque interrupteur est mesuré entre deux périodes où tout est actif ; la variation est l’écart à leur moyenne, et l’écart entre ces deux
périodes est montré comme bruit. Tout est remis en place après chacun (environ une minute au total). Le résultat est une page dans la
liste des rapports. Désactiver montre ce que quelque chose coûte ici, pas comment le rendre moins cher, et les coûts se recouvrent.
Pas pendant un enregistrement (cela s’y mélangerait). En ligne de commande : `-GMNetProfilerExperiment=gpu|cpu|all`
(`-GMNetProfilerExperimentAfter=<s>`, 10 par défaut, et `-GMNetProfilerQuit` pour quitter une fois la page écrite).

## Unreal Insights

**Enregistrer une trace Unreal Insights** dans la fenêtre du profileur est activé par défaut, avec le canal `net`
(`-GMNetProfilerInsights`, ou `=<canaux>`, sur la ligne de commande d’un build empaqueté ou d’un serveur) : une trace démarre et s’arrête
avec chaque capture, et le rapport la lit (voir plus haut). Le fichier `.utrace` est écrit à côté du rapport, le rapport le nomme, et
chaque saccade et chaque marqueur y est un signet. **Ouvrir dans Unreal Insights** ouvre la trace du rapport affiché.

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
  `gm.NetProfiler.InsightsPartMB` (0 = ainsi, -1 = toujours un seul fichier, N = parties de N Mo). L’instant entre deux parties (une ou
  deux frames) n’est pas dans la trace ; Ouvrir dans Unreal Insights ouvre la première partie.
- Exactement les canaux choisis sont enregistrés ; leur état d’avant est rétabli ensuite.
- Une trace que quelqu’un d’autre enregistre déjà (celle de GM Client Profiler, le bouton de trace de l’éditeur, `-trace=` en ligne de
  commande) n’est jamais arrêtée ni redémarrée. La capture l’utilise à la place : les saccades y sont mises en signets, les canaux dont
  cette capture a besoin et qu’elle n’enregistre pas (`net`) sont activés pour la capture (désactivés ensuite), et le rapport lit ses
  frames et ses octets par classe d’acteur dans le ou les fichiers de cette trace. Le rapport nomme ce fichier ; il n’est pas supprimé avec
  le rapport. Une trace envoyée à un serveur de traces au lieu d’un fichier ne peut pas être lue ensuite.
- Un rapport écrit pendant que la capture continue (`-GMNetProfilerReportAfter` sans `-GMNetProfilerQuit`, comme sur un serveur laissé en
  marche) lit sa trace quand la capture s’arrête (`gm.NetProfiler.Stop`) ; la lecture prend de la mémoire et un cœur de processeur, ce qui
  se verrait dans les frames encore enregistrées. Si le serveur est fermé avant, ouvrir le rapport dans la fenêtre du profileur la lit.
- Le traçage ajoute un coût à chaque frame. Les réglages de l’exécution du rapport disent s’il était actif, pour ne pas comparer par
  erreur des exécutions avec et sans ; la frame où la trace a démarré est exclue des valeurs.
- **Copier comme options de lancement** copie la ligne de commande qui enregistre de la même façon dans un build Development empaqueté
  ou un serveur.

## Assistants IA (MCP, UE 5.8+)

À partir d’Unreal Engine 5.8, le plugin donne aux assistants IA (Claude, Cursor, VS Code Copilot ou tout client MCP) un
accès en lecture à vos enregistrements via le serveur Model Context Protocol du moteur. Posez vos questions simplement, par
exemple « Combien vont me coûter 2 000 joueurs par mois ? », « Quelle classe répliquée envoie le plus à chaque joueur ? » ou
« Ma modification a-t-elle réduit les octets par connexion ? » ; l’assistant appelle les outils ci-dessous et répond à partir
de vos enregistrements.

Configuration, une seule fois :

1. Activez **Model Context Protocol** (Édition > Plugins, Experimental) et redémarrez l’éditeur.
2. Démarrez son serveur : Paramètres du projet > Plugins > Model Context Protocol > **Auto Start Server**, ou lancez l’éditeur
   avec `-ModelContextProtocolStartServer`. Il écoute sur `http://127.0.0.1:8000/mcp` (connexions locales uniquement).
3. Connectez votre assistant à cette adresse. Claude Code : `claude mcp add --transport http unreal http://127.0.0.1:8000/mcp`

Les outils se trouvent dans le toolset `GMNetProfilerToolset` (la recherche d’outils du moteur le liste sous `list_toolsets`) :

| Outil | Répond à |
|---|---|
| ListCaptures | Enregistrements, du plus récent au plus ancien (filtre par rôle : Server, Client, Game, Editor) |
| GetCaptureSummary | Chiffres clés et corrections recommandées avec leurs preuves |
| GetConnectionCosts | Octets par seconde par connexion, classes et objets répliqués qui envoient le plus, seconde de pointe de chaque connexion |
| GetBandwidthSpikes | Secondes au-delà du double du trafic habituel, et ce qui l’a envoyé |
| GetServerTickBreakdown | Net receive, actor tick, net send face à l’intervalle de tick ; pertes, ping, saturation |
| GetServerHiddenWork | Animation, composants d’effets et de son, et acteurs d’effets sur un serveur dédié |
| EstimateServerCost | Coût mensuel du trafic sortant et des machines pour vos nombres de joueurs et vos prix |
| GetCostSavings | Ce qui coûte le plus d’argent par mois : classes répliquées, scopes du game thread, travail invisible |
| CompareCaptures | Avant/après par métrique, verdict de régression, page de comparaison |
| GetRecordingStatus, StartRecording, StopRecording | Enregistrer dans cet éditeur (l’assistant demande avant d’enregistrer) |

À propos de l’estimation du coût serveur :

- Elle demande un enregistrement fait sur le serveur dédié avec des joueurs connectés ; l’assistant vous demande vos prix
  (trafic sortant par Go, machine par heure) et vos nombres de joueurs : le plugin ne contient aucun prix.
- Avec un seul enregistrement, le temps de réplication est pris comme travail par joueur et le reste du tick comme fixe.
  Enregistrez un second enregistrement serveur avec un nombre de joueurs nettement différent : les parts fixe et par joueur
  sont alors mesurées.
- La capacité n’est limitée que par le CPU du serveur (les limites de mémoire et de bande passante ne sont pas appliquées), le
  CPU de la machine d’enregistrement est pris pour celui du serveur, et les machines sont comptées pour le pic toute la journée.
  Chaque réponse liste ces hypothèses et un niveau de confiance. C’est une estimation, pas un devis.

Remarques :

- En lecture seule, sauf l’enregistrement : les outils lisent les rapports dans `Saved/Profiling/GMNetProfiler` et ne
  modifient rien d’autre.
- Le serveur MCP et son port appartiennent au plugin Model Context Protocol d’Unreal et ne tournent que si vous l’activez et
  le démarrez ; GM Net Profiler n’ouvre aucun port. Les rapports ne quittent votre machine que si votre assistant les envoie.
- Sous 5.8, le plugin dépend du plugin expérimental **Toolset Registry** du moteur, que l’éditeur active alors (avec Python
  Editor Script Plugin, Editor Scripting Utilities et File Sandbox). Pour les laisser désactivés, retirez les modules
  `GMNetProfilerCoreMCP` et `GMNetProfilerMCP` et l’entrée `ToolsetRegistry` de `GMNetProfiler.uplugin`.
- Éditeur uniquement, Windows uniquement. Les versions du plugin pour UE 5.4 à 5.7 ne contiennent pas ce toolset.

## Langues

Les menus de l’éditeur, la fenêtre du profileur et les notifications suivent la langue de l’éditeur. Incluses : anglais, coréen,
japonais, chinois simplifié, allemand et français. L’overlay en jeu utilise la même langue que les rapports, quelles que soient les
langues de votre jeu ; `gm.NetProfiler.OverlayLanguage en` (ou `ko`) en choisit une. Chaque rapport HTML contient toutes ces langues
dans un seul fichier : les boutons en haut à droite passent de l’une à l’autre sans script, et le rapport s’ouvre dans la langue de celui
qui l’a écrit (la langue de l’éditeur dans l’éditeur, celle du système d’exploitation dans un jeu ou un serveur). Les fichiers CSV et
JSON sont toujours en anglais, pour que scripts et CI lisent partout les mêmes clés. Le plugin n’ajoute jamais de langue à la liste des
langues de votre jeu.

## Lire le rapport

Les sections communes (verdict, Travail par frame, Saccades, Marqueurs, Canaux, Session entière) fonctionnent comme dans
[GM Client Profiler](../GMClientProfiler/README.fr.md#lire-le-rapport).
Sur un serveur, le budget est son intervalle de tick (`NetServerMaxTickRate`, par ex. 33.3 ms à 30 Hz) et le verdict utilise le temps de
**travail** par frame, donc un serveur au repos jusqu’à son prochain tick n’est pas compté comme lent.

**Ce qui utilise la bande passante** (par acteur, objet, propriété) est ce que montre Networking Insights d’Unreal Insights : enregistrez
avec `-trace=default,net -NetTrace=1 -tracefile`. Le rapport dit si une telle trace était en cours et nomme le fichier (saccades et
marqueurs y sont en signets). Le profileur lui-même ne détaille pas la bande passante par classe : le moteur ne le fournit pas à bas coût
pendant que le jeu tourne, et une estimation ne serait pas exacte.

**Les réglages de l’exécution** listent ce qui façonne les valeurs, comme dans GM Client Profiler. Sur un serveur dédié, c’est la limite
de fréquence d’images et la fréquence de tick du serveur ; partout, l’**émulation réseau** en vigueur sur le net driver du monde profilé
(`PktLag`, `PktLagVariance`, `PktJitter`, `PktLoss`, `PktDup`, `PktOrder`, `PktIncomingLagMin/Max`, `PktIncomingLoss`, définis par les
commandes `NetEmulation.*` ou des options comme `-PktLag=`). Un changement pendant la capture est listé avec son heure et sa frame.

La section **Réseau** ajoute :

- **Résumé du trafic** : moyenne et pic (sur 1 s) des Ko/s envoyés et reçus pour le monde profilé, et perte de paquets dans les deux sens,
  sur les lignes de jeu (chargements de carte, chauffe et écritures de rapport exclus, comme pour les autres valeurs).
- **Connexions** : par connexion, triées par fréquence de saturation : temps de connexion, Ko/s envoyés, sa **limite** (le débit que le
  moteur lui autorise : le plus bas entre `MaxClientRate` / `MaxInternetClientRate` du serveur et `ConfiguredInternetSpeed` /
  `ConfiguredLanSpeed` du client ; une plage s’il a changé), Ko/s reçus, **Saturée** (part de ses ticks où elle avait épuisé son quota de
  bande passante, si bien que le moteur a retenu la réplication vers elle), saturation dans les 3 premières secondes après l’arrivée
  montrée à part (la réplication initiale atteint normalement la limite un instant), réplications retenues, aller-retour moyen / max, perte.
  Les connexions s’appellent `Client 1`, `Client 2`, ... (`Server` sur un client) pour pouvoir partager les rapports sans adresses de
  joueurs ; `gm.NetProfiler.ShowAddresses 1` les nomme plutôt par `ip:port`.
  Une connexion saturée signifie que le jeu envoie plus que ce que permet la limite de débit : envoyez moins (pertinence, fréquence de mise
  à jour, dormance, propriétés plus petites) ou relevez les limites.
- **Coût selon le nombre de connexions** : world tick et envoi réseau à chaque nombre de joueurs connectés, et le coût estimé de chaque
  connexion en plus (une droite passant par les valeurs typiques), pour voir comment le serveur passe à l’échelle.

## Canaux

| Canal | Ce que c’est | Source moteur |
| --- | --- | --- |
| World tick | Tout `UWorld::Tick` du monde en réseau | `OnWorldTickStart` -> `OnWorldTickEnd` |
| Net receive | Paquets et RPC entrants (`UNetDriver::TickDispatch`) | `OnWorldTickStart` -> `OnPostTickDispatch` |
| Actor tick | Tous les groupes de tick : acteurs, composants, physique | `OnWorldPreActorTick` -> `OnWorldPostActorTick` |
| Net send | Réplication et envoi (`UNetDriver::TickFlush`) | `OnPreTickFlush` -> `OnPostTickFlush` |
| Sent / Received | Octets par frame, y compris l’estimation par le moteur d’un en-tête IP/UDP de 28 octets par paquet | `UNetDriver::OutTotalBytes` / `InTotalBytes` |
| Packets sent / received | Paquets par frame | `UNetDriver::OutTotalPackets` / `InTotalPackets` |
| Sent / Received packets lost | Perte signalée par l’autre côté / trous de séquence détectés | `UNetDriver::OutTotalPacketsLost` / `InTotalPacketsLost` |
| Connections, Saturated connections | Connexions ouvertes ; celles qui ont atteint leur quota de bande passante dans cette frame | `ClientConnections`, analyse de saturation de `UNetConnection` |
| Round trip (avg / worst connection) | Estimation par le moteur de l’aller-retour de chaque connexion | `UNetConnection::AvgLag` |
| Frame, Frame (work), Idle | Comme dans GM Client Profiler ; sur un serveur, Idle est l’attente du prochain tick | `FApp` |
| Memory (physical / committed), System memory free | Working set et mémoire engagée du processus, mémoire physique libre ; une croissance régulière sur la session est signalée (vérification de fuite mémoire, `-GMNetProfilerMaxMemoryGrowth=` en CI) | L’instantané mémoire par frame du moteur |

## Console, variables et ligne de commande

Le même ensemble que GM Client Profiler, avec le préfixe de console `gm.NetProfiler.` et le préfixe d’option `-GMNetProfiler` :

| | |
| --- | --- |
| Commandes | `Start`, `Stop`, `Report [frames]`, `ExportHtml [path]`, `ExportCsv [path]`, `Marker <text>`, `OpenWindow`, `Experiment [gpu\|cpu\|all]`, `ExperimentCancel` |
| Variables | `TargetFPS` (défaut serveur : sa fréquence de tick), `HitchMultiplier` (2), `WarmupSeconds` (0), `BufferFrames` (18000), `Overlay`, `MenuKey` (Ctrl+F11), `RecordKey` (Ctrl+Shift+F11), `CornerButton` (-1), `OverlayKey`, `OverlayReportKey` (pas de touche), `OverlayScale`, `OverlayLanguage` (comme les rapports), `CaptureName` (vide), `Insights` (1), `InsightsChannels`, `InsightsExtra`, `InsightsMaxMB` (2048), `InsightsMaxSeconds` (0), `InsightsNamedEvents` (0), `InsightsPartMB` (0), `RecordPIE`, `AutoReportOnExit` (1), `ShowAddresses` (0), `Baseline` (chemin d’un rapport), `MaxRegression` (10) |
| Options | `-GMNetProfiler`, `-GMNetProfilerName=<text>`, `-GMNetProfilerReportAfter=<s>`, `-GMNetProfilerQuit`, `-GMNetProfilerCI`, `-GMNetProfilerMaxOverBudget=<%>`, `-GMNetProfilerMaxHitches=<n>`, `-GMNetProfilerWarmup=<s>`, `-GMNetProfilerInsights[=<channels>\|0]`, `-GMNetProfilerOverlay=<1|2>`, `-GMNetProfilerBaseline=<report>`, `-GMNetProfilerMaxRegression=<%>`, `-GMNetProfilerMaxMemoryGrowth=<MB/min>`, `-GMNetProfilerExperiment=<gpu\|cpu\|all>` |

Exemple de CI (code de sortie 0 = réussite, 1 = échec, 2 = un rapport n’a pas pu être écrit ; le résumé JSON inclut les valeurs réseau) :

```
UnrealEditor.exe MyGame.uproject /Game/Maps/Arena -server -GMNetProfilerReportAfter=600 ^
  -GMNetProfilerQuit -GMNetProfilerCI -GMNetProfilerWarmup=30 -GMNetProfilerMaxOverBudget=1
```

La comparaison avec un rapport de référence (travail de tick du serveur, P99, 1% low, saccades par minute ; une régression fait échouer
la CI) fonctionne comme décrit dans [GM Client Profiler](../GMClientProfiler/README.fr.md#comparer-avec-une-référence).

## Précision

Vérifié avec plusieurs clients sur une même machine, chaque processus exécutant le profileur : un serveur dédié sur une scène de stress
avec des acteurs mobiles répliqués (5.8), un serveur dédié empaqueté en vrai jeu dans Lyra (5.8), un serveur dédié lancé depuis l’éditeur
avec `-server` (5.6 et 5.8, Lyra) et un serveur d’écoute empaqueté en vrai jeu dans Lyra (5.6, moteur du launcher) :

- Les octets et paquets que le serveur déclare avoir envoyés égalent ce que les clients déclarent avoir reçu, et inversement, aux frames
  près en bordure de la fenêtre comparée (généralement moins de 0.5 %). Avec un client limité à 4000 o/s, c’est exactement cette
  connexion qui est signalée saturée et plafonnée.
- Un serveur lancé depuis l’éditeur avec `-server` mesure le trafic d’un serveur empaqueté, pas son coût CPU : dans Lyra (5.8, deux clients
  pilotés, même carte), ses octets et paquets par seconde étaient à moins de 4 % de ceux d’un serveur dédié empaqueté, tandis que son world
  tick et son travail par frame prenaient environ 1.5 fois plus de temps (build éditeur, contenu non cuisiné ; médiane du world tick 5.5 ms
  contre 3.6 ms). Utilisez-le pour la bande passante, la réplication et les comparaisons avant/après dans la même configuration ; jugez le
  budget de tick sur un serveur empaqueté. Un serveur d’écoute empaqueté rend aussi le jeu de l’hôte, donc sa frame est une frame de jeu.
- Serveur dédié Linux empaqueté (5.8, Ubuntu 26.04 sous WSL 2, clients Windows) : au repos avec un client, octets et paquets dans les deux
  sens étaient égaux ; sur la scène de stress avec trois clients, ils concordaient à 0.03 % près sur 61 s, sans perte. Sa trace s’est
  ouverte dans l’éditeur Windows et a complété les causes et le trafic par acteur. Arrêté avec SIGTERM ou Ctrl+C pendant l’enregistrement,
  il se termine avec le code de sortie 0 et écrit le rapport de ce qu’il a enregistré jusque-là.
- Problèmes connus créés exprès sur des serveurs dédiés empaquetés (5.8, Linux et Windows, un client, trace lue dans l’éditeur Windows) :
  un tick d’acteur de 25 ms est nommé en premier avec 25.0 ms par tick ; la perte de paquets émulée est signalée telle que le moteur l’a
  comptée ; une classe dont le tableau répliqué change à chaque frame est nommée en premier dans le trafic par classe ; le travail que
  personne ne voit sur un serveur est trouvé avec ses nombres connus (meshes animés, acteurs d’effets, composants de son).
- Réception réseau + tick des acteurs + envoi réseau ne dépassent jamais le world tick, et le world tick ne dépasse jamais le temps de
  travail par frame.
- Quand un récepteur se bloque quelques secondes (son tampon de socket déborde), les paquets que le moteur déclare perdus apparaissent dans
  les canaux de perte : la perte est signalée, pas cachée.
- Objets répliqués : avec trois acteurs toujours pertinents dont le tableau répliqué change à chaque frame à côté de 150 acteurs mobiles, le
  détail par connexion nomme cette classe en premier (deux tiers des données d’objets sur chaque connexion) ; les octets par connexion
  égalent ceux du moteur à son estimation d’en-tête UDP/IP près.

## Limites

- Problème du moteur UE 5.8 : un jeu, client ou serveur Development ou Test empaqueté qui a enregistré le canal Unreal Insights `cpu` se
  termine avec le code de sortie 777003 au lieu de 0 à sa fermeture, après un arrêt normal avec tous les fichiers écrits (une vérification
  du moteur sur les tampons de trace par thread pendant les destructeurs globaux ; le `-trace=cpu` propre au moteur fait de même ; vérifié
  sur 5.8.4, pas sur 5.6.1). Quand ce profileur a activé le canal, le processus se termine plutôt avec son propre code après l’arrêt du
  moteur : 0, ou avec `-GMNetProfilerQuit` en mode CI 1 / 2. Une trace lancée par quelqu’un d’autre (`-trace=cpu`) se termine toujours
  avec 777003 ; le profileur ne change pas la sortie des processus qu’il n’a pas tracés (ni des commandlets).
- Les données répliquées sont détaillées par objet et par classe (d’après la partie réseau de la trace), pas par propriété ; Networking
  Insights d’Unreal Insights montre les propriétés pour la même trace. Le coût CPU de la réplication d’un acteur n’est pas séparé du scope
  du net driver.
- Une trace s’arrête à `InsightsMaxMB` (2048 Mo) : les parties ultérieures d’une longue session ne sont pas détaillées.
- Lire une trace demande une mémoire libre d’environ 8 à 9 fois sa taille ; avec moins de mémoire libre au départ, la trace est écrite en
  parties (voir Unreal Insights), et si même une partie ne peut pas être lue alors, elle n’est pas lue et le rapport le dit (la rouvrir
  dans la fenêtre du profileur réessaie).
- Pendant la lecture d’une trace, le log `LogTraceServices` du moteur est rendu muet (UE 5.6 consigne comme erreurs des horodatages GPU
  désordonnés de quelques microsecondes et les corrige lui-même ; un pipeline qui échoue sur les erreurs de log échouerait à chaque
  capture). Il est remis à son niveau de démarrage ensuite.
- Les nombres d’octets sont ce que compte le moteur, estimation d’en-tête IP/UDP comprise, pas une capture de paquets.
