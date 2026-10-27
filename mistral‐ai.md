### [1. Prologue] The Road Show 2.0 Project: Origins, Goals & Challenges

Bonjour à tous,

Je suis Samuel from France et suis fier de vous présenter mon projet de kit de conversion sur un de mes flippers préférés le Williams Roadshow de 1994. Mon objectif a été de recréer une nouvelle histoire avec des règles plus modernes et de nouveaux visuels pour cette version 2.0.

L'idée est née suite au démarrage d'un projet de flip 100% homebrew et, toujours en cours de réalisation, mais qui a pris plus de retard que prévu sur la création de la partie matérielle. Mon meilleur pote Pierre Dimitri et moi avions terminé le code de ce flipper homebrew et, mi 2024, frustrés de ne pas pouvoir voir notre travail de conception et de développement tourner sur une vrai machine, j'ai décidé de me lancer sur une machine présente dans ma gameroom depuis 2017.

J'ai donc commandé une carte P-ROC (Pinball – Remote Operations Controller / 1ere génération) de chez Multimorphic et nous avons construit une nouvelle version custom from scratch du flipper original de Pat Lawor. Voici donc "RoadShow 2.0 - Where’s my Dozer At ?"

Depuis le début d'année dernière 2025, nous avons travaillé à la définition des règles, développé le code complet avec MPF, fait les ajustements et modifications nécessaires sur la machine et surtout passé des heures et des heures de tests ! Je compte vous présenter tout ça au travers de ce thread sur ce forum.

La machine est presque terminée, il me reste à faire une nouvelle version du translite, finaliser les nouveaux décals (et les poser!). Le code est en version 0.95, seule la grande finale wizard n'est pas encore réalisée. 

Mon rêve serait de trouver une ou des personnes motivés pour m'aider dans le portage "virtuel" sur Visual Pinvall FX (VPX) afin que le flipper puisse être joué par le plus personnes possibles. Si l'aventure vous tente n'hésitez pas à me contacter !

Image du flip.

Les modifications majeures :
* P-ROC et PC dans le fronton
* Grand écran LCD 17' dans le fronton
* Remplacement du toy radio rouge en plastique à droite au dessus des bumpers par un mini écran LCD 5'
* Lance bille automatique (Auto Launch Assembly) pour les multibilles et le ball save
* Changement de la lockbar et ajout d'un bouton action sur celle-ci

Le nouveau thème : Partez en road trip à travers les États-Unis, de New York à San Francisco, accomplissant des missions urbaines, des défis quotidiens et des modes multi-billes pour aider Red & Ted à retrouver leur légendaire Bulldozer et obtenir la récompense ultime.

Les personnages :
* Ted Bulldozer operator
* Red The Boss!
* Cab Taxi Driver
* Bob Financier

J'ai posté les règles complètes sur le site tiltforums ici : 

Les règles en images : image des fichiers draw.io

Et puisqu'une démonstration vaudra toujours mieux qu'un long discours vous pouvez voir à quoi ressemble le gameplay sur cette video youtube : 

Rester brancher sur mes posts pour connaître la suite en détails de ce projet de création.

### [2. Hardware] Installing the Proc & MPF Configuration for Road Show 2.0

Commande de la carte PROC

Installation à la place de la CPU WPC d'origine, raccordé à la driver et fliptronic

Tests sous Linux et sous Windows OK / PC à l’extérieur du flip dans un premier temps

Choix de Linux à terme

Configuration rapide de MPF

Problème sur l'extension drivers, 3 flashers ne sont pas pilotés par le software

choix du passage en MPF 0.80

Conservation du DMD

### [3. Mechanics] The Auto-Launcher Plunger System & new Lockbar with Button

Une modification majeure de la machine a constitué à intégrer un lanceur automatique (côté droit car il y a deux lanceur sur le Roadshow).
Nous y sommes habitués car toutes les machines en possèdent un depuis la fin des années 90 mais ce n'était pas encore le cas en 1994, date de sortie de ce modèle.

Deux avantages indéniables grâce à cet ajout mécanique : le ball save automatique (single et multibilles) et pouvoir se passer de locks physiques pour les multibilles. Grâce à mécanismes, nous avons pu caler pas moins de 7 multibilles dans la course à travers les états unis, et avec les wizards mode : riot, friday's challenge et la grande finale, le nombre de MB monte à une dizaine !

Mais ou vais-je bien pouvoir prendre du voltage pour alimenter la bobine du lanceur automatique ? Et bien le plus loin possible, je suis aller chercher la tension électrique depuis le knocker qui était en haut à gauche de la backbox de la caisse !

Pour tester tout ça, j'ai alors récupérer le lanceur d'un de mes Stern que j'avais à la maison à l'époque : un modèle SAM, The Walking dead. Et figurez vous que je me suis rendu compte que c'était exactement la même référence de bobines (AE-23-800), incroyable non ?

Quelques heures plus tard, le lanceur était installé et branché dans le Roadshow, un petit configuration de MPF pour lui dire que c'est désormais la coil du knocker qui fait office d'auto launcher et le tour est joué, à nous le ball save et les multibilles.

Pour donner un coup de jeune supplémentaire, j'ai aussi décidé de rajouter une nouvelle lockbar avec un action button. Là encore, difficile de passer à côté de cette feature sur un flipper moderne, c'est tout de même très pratique dès lors qu'il faut faire activer la sélection d'un choix par le joueur dans les règles du jeu, et c'est tout à fait ce dont nous avions besoin pour le choix des villes à travers les états unis : missions ou multibilles, ou encore pour le choix des perks sur certaines des villes qui donnent des bonus pour le reste de la partie.

Je n'avais pas envie de me lancer dans le perçage d'un trou dans une lockbar existante, et me suis rapidement tourner vers un achat d'une lockbar neuve, et donc aussi d'un porte lockbar. Pour ce dernier, la taille est standard, il faut bien sûr prendre un modèle pour pouvoir poser le switch sous le bouton, par contre, pas facile de trouver une Lockdown Bar widebody. Heureusement JJP a eu la bonne idée de faire un flipper de ce type avec des dimensions équivalentes à celles de bally/williams avec le modèle The Hobbit.

Je me suis donc procurer ce modèle et un Lockdown Bar Receiver Assembly puis installé ces nouveaux élément dans le cabinet du flipper. A nouveau, j'ai eu besoin de récupérer un switch existant pour pouvoir le placer sous le boutton Action, mais ici j'ai rapidement trouvé le Extra Ball Buy-in Button à droite du cabinet, et quelques fils dérivés m'ont permis de récupérer les contacts du switch et la lumière associée. A nouveau, le tour était joué.

Voilà pour les modifications mécanique, j'espère que ça pourra servir si à l'avenir il vous prend l'envie de vous lancer dans l'aventure d'une remake 2.0. Restez à l'affue pour les prochains posts. Bye !

### [4. Displays] PC dans la backbox, Main Display, Mini LCD & DMD Integration

Nous consacrons ce quatrième post à la partie graphique/display de notre jeu.

A l'heure du choix du mini PC, j'ai choisi de partir sur les petits modèles de chez Nipogi (Intel N95/16GB RAM) avec deux sorties écrans (HDMI et Displayport), c'est beaucoup trop puissant pour faire juste tourner Godot+MPF mais j'ai tout de même un peu utilisé les outils de dev comme VS code et c'est bien pratique. Un PC récent de ce type là permet aussi de démarrer rapidement, avec une distribution LUbuntu, et le lancement automatique de Godot+MPF au démarrage, il faut compter une ou deux minutes pour pouvoir lancer une partie au power up, ce qui reste de bonne facture par rapport à un flip récent comme un SPIKE ou JJP.

Branché sur ce PC, l'objectif pour nous a été de démarrer un design moderne de display avec un écran LCD 17''. Accroché au panel en bois du GI du fronton et la création d'un nouveau translite dédié, nous avons pu partir sur une reconception complète de l'univers Roadshow 2.0 avec ces personnages et son histoire. Nous y reviendrons.

Et comme c'est la mode également actuellement, nous avons rajouté une petit écran sur le plateau (Funhouse and Fishtales remake en ont aussi un). C'est à la place de la radio rouge en plastique, au dessus des bumpers à droite du plateau, que viendra se loger le petit écran LCD 8''.

Incontournables depuis quelques temps déjà, les IAgen (text2image) permettent de donner vie à vos créations graphiques les plus folles. J'ai démarré par la création des nouveaux personnages et de l’univers du Roadshow 2.0 avec le logiciel de Midjourney (version 7 en mai 2025) et rapidement je suis passé au moteur de vidéos sur ce même site (juin 2025). Quelques mois plus tard (fevrier 2026), j'ai complété les créations avec le logiciel de Google : Nano Banana 2 qui offre de grandes capacité d'éditions.

D'autres LLM peuvent alors être utilisés pour augmenter le processus d'idéation. Par exemple, la création de visuels dédiés au bonus perk obtenus dans 4 des villes (boost Jackpot, add-a-ball on action button, add ball save timer...) permet d'obtenir des images fun et rapidement.

J'en avais déjà parlé un peu plus tôt, mais c'est bien avec le plugin MPG GMC (Godot) que toutes ces créations graphiques prennent de la valeur, en effet, les concepts de slides et widgets peuvent s'interface désormais (mpf version > 0.8) avec ce moteur de jeu multiplateformes très puissant, qui a des fonctionnalités avancées pour réaliser des animations avec peu d'effort.

Nous avons même réussi facilement à intégrer un petit jeu en video mode dans lequel notre bulldozer préféré doit éviter les flying rocks !

Comme vous pouvez le constater sur les photos, mon premier choix a été de conserver le DMD couleur pour en faire un écran supplémentaire. Néanmoins, lors des présentations de la machine sur deux salons, nous somme revenus sur cette décision, en effet, la majorité des joueurs de flippers sont habitués à regarder le DMD et se limite à cette hauteur de vue, ce qui fait que l'écran LCD où nous avions concentrés tout notre travail visuel et d'animation n'était pas exploité par les joueurs, et donc une nouvelle version du translite est en cours d'installation et je vous ferai profité des photos dans un prochain post. 

A bientôt.

### [5. Audio] Sound System: Speakers, Effects & Music

Merci beaucoup Mr Bigg pour ton retour, ça fait plaisir ! J'espère que tu auras l'occasion de jouer à notre modèle un jour aussi :)

Pour ce nouveau post sur le forum, nous allons détailler un peu plus la partie son/audio de la machine.

Tout d'abord, côté matériel, le son sort désormais directement depuis le PC qui est dans le fronton, afin de bénéficier d'une qualité optimisée, j'ai décidé de changer les haut parleurs. J'ai opté pour un kit SonataSPK, excellent matériel de l'équipe Pinsound. Une fois installés dans le fronton et le cabinet, pour le subwoofer, et recâblés, j'ai positionné un petit amplificateur 2.1 en interface. Comme indiqué dans le poste précédent, j'ai supprimé le speaker panel et le DMD, les speakers sont donc directement attachés au front désormais, comme vous le voyez sur la photo.

Et voilà, du son haute qualité, prêt à nous faire bouger durant des parties endiablées.

En ce qui concerne la musique, un Best Of de ma playliste personnelle est venu alimenté toute la bande son et tourne autour du funk, de la soul et du R&B américains de la fin des années 50 au début des années 80 — l'âge d'or du groove, perfectly coherent with the game's US road-trip theme. Ci-dessous un extrait des musiques utilisées. 

Avec Godot MC, le nouveau plugin Audio de MPF, il est très facile de gérer les fichiers sons, et une fonction particulière "AudioStreamRandomizer" permet de lancer aléatoirement une musique dans une liste.

Pour les effets spéciaux, j'ai pioché dans les sons trouvés sur Internet et aussi sur quelques vieux classiques WPC comme le Twilight Zone ou Monster Bash.

Les callouts des voix sont extremement importants pour le jeu, en effet ils permettent au joueur de savoir quels tirs réalisés sans avoir à lever la tête, regardé l'écran et perdre la bille par inattention ! Avec désormais quatre personnages, c'est plus de 300 callouts qui ont été intégrés au code et calés sur les évènements au fur et mesure de l'avancée dans le jeu.

Pour m'aider sur cette partie, j'ai utilisé l'IA d'Elevenlabs, bien connu pour son moteur text2speech. Toutes les callouts originaux m'ont permis de reproduire les voix de Ted & Red et leur faire dire des nouvelles phrases, et les voix pré enregistrées d'Elevenlabs sont venues complétées pour les deux nouveaux personnages Cab & Bob.

Enfin, le dernier point sur lequel j'ai pas mal cherché c'est la manière dont j'allais pouvoir gérer les mouvements de bouches des deux têtes au fond du plateau. Pour cela je me suis arrêté sur le choix des fonctions MPF "shows" : steps of instructions for things that can be "played" in a certain order with specific timings. Associés à la commande "events_when_played" du "sound_player", j'ai pu créer autant de séquences de mouvements de bouches pour Ted & Red. Voici un exemple pour le callout "Double Jackpot" de Ted.

C'est tout pour cette partie audio, bonne journée à tous !

### [6. Artwork] Translite and Decals Design

### [7. WIP] What’s Next for Road Show 2.0?

-------------------------------------------
En vrac, pour mémo :
* les IA gen (4.5.6.)
* les clins d'oeils aux WPC (4)
* les voix avec elevenlabs (5.)
* la tracklist de grooves (5.)
* les mouvements de bouches (5.)
* showcreator (?)
--- done ---
* trouver des amateurs pour un portage en VPX ! (1.)
* pc du début puis pc dans le flip (2)
* montée de version mpf 0.57 vers 0.80-dev (2.)
* penser au draw.io en complément des règles sur tiltforums (1.)