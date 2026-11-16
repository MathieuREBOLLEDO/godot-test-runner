# Features

Registre des fonctionnalités de l'addon : une fiche par fonction, avec son
but, ses interactions et les documents qui la décrivent. Lu par Project Hub
(onglet Features), au même format que le mecaniques.md d'un jeu. Tenu à
jour par Claude quand il crée, change ou coupe une fonction.

Format d'une fiche (garder les noms de champs, une ligne chacun) :
- `type` : famille de la fonction (runner, test, entrées, propre au jeu).
- `parent` : titre de la fiche qui la regroupe (facultatif).
- `statut` : à définir, à faire, en cours, à retravailler, fait ou coupé.
- `but` : à quoi elle sert, en une phrase.
- `relations` : une sous-ligne par interaction, « ce qu'on touche → effet ».
- `liens` : autres fiches liées, par leur titre.
- `docs` : fichier.md › section ; « ; » entre deux.
- `tests` : noms des fichiers de test, « ; » entre deux (facultatif).
- `projets` : projets pour lesquels la fonction est propre, « ; » entre
  deux. Sans ce champ, la fonction est commune à tous les jeux.

## Runner headless
- type : runner
- statut : fait
- but : lancer tous les tests d'un projet sans écran, vite et de façon déterministe.
- relations :
  - --dir, --filter, --timeout → dossiers, noms et délai choisis
  - --fixed-fps 60 → chaque image vaut 1/60 s
  - Sortie → 0 si tout passe, 1 sinon
- docs : README.md › Lancer
- tests : test_test_runner

## TestCase
- type : test
- statut : fait
- but : écrire un test en GDScript, avec attentes en temps de jeu et asserts.
- relations :
  - before_all, before_each... → préparation et nettoyage
  - seconds, physics_frames, until → attendre en temps de jeu
  - add_test_node → nœud libéré après le test
  - Après chaque test → pause levée, time_scale à 1, scène vide
- docs : README.md › Écrire un test
- tests : test_test_runner

## Erreurs relevées
- type : test
- parent : TestCase
- statut : fait
- but : faire échouer un test sur toute erreur moteur, de script ou push_error.
- relations :
  - expect_error → erreur attendue
  - Erreurs « Not supported by this display server » → ignorées en headless, comptées
- docs : README.md › Écrire un test
- tests : test_test_runner

## TestInput
- type : entrées
- statut : fait
- but : appuyer sur les actions au début de l'image physique, vues par _physics_process.
- relations :
  - tap, hold, press, release → appui d'une image, d'une durée ou jusqu'au relâchement
- docs : README.md › Entrées
- tests : test_test_runner

## Tests des addons
- type : runner
- statut : fait
- but : faire tourner les tests de chaque addon dans un jeu qui l'embarque.
- relations :
  - --dir=res://addons/<nom> → tests d'un addon seul
- docs : README.md › Lancer

## Suite de Gringo
- type : propre au jeu
- statut : fait
- but : la suite de tests de Gringo, lancée par tests/run_tests.ps1 et par Project Hub.
- relations :
  - tests/run_tests.ps1 -Tools → tests du jeu et des addons
  - Tests des addons → godot-debug-menu, game_feel, qa, balance_sheet, level_tools, text_editor, settings_menu
- projets : ProjetGringo

## Suite de RoguePinball
- type : propre au jeu
- statut : fait
- but : la suite de tests de RoguePinball.
- projets : RoguePinball
