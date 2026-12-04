# Instructions du projet ESP32-C6 (domotic-wifi)

## Contexte matériel
- Carte : **ESP32-C6 #2** (fqbn `esp32:esp32:esp32c6:CDCOnBoot=cdc`), framework Arduino
- Port série : `COM5`, défini dans `wifi-interface/sketch.yaml` (vérifier avec `arduino-cli board list` si doute)
- Vitesses série : 115200 bauds
- `CDCOnBoot=cdc` (« USB CDC On Boot » = Enabled) : `Serial` passe par l'USB natif (COM5). Sans cette option, `Serial` = UART0 sur broches GPIO et les logs du sketch n'apparaissent pas sur COM5 (seule la ligne `ESP-ROM:...` est visible).

## Chaîne de build
1. Compiler : `arduino-cli compile wifi-interface` (fqbn lu dans `sketch.yaml`), ou explicitement `arduino-cli compile --fqbn esp32:esp32:esp32c6:CDCOnBoot=cdc wifi-interface`
2. Téléverser (uniquement sur demande explicite) : `arduino-cli compile --upload wifi-interface` (fqbn + port COM5 lus dans `sketch.yaml`)
3. Vérifier au moniteur série : `arduino-cli monitor --port COM5 --config baudrate=115200` (commande bloquante : l'ouvrir dans un onglet/fenêtre dédié)
4. Script tout-en-un disponible : `.\deploy.ps1`

## Règles de travail
- Après chaque modification du code C++, **compiler systématiquement** avec `arduino-cli compile`.
- En cas d'erreur de compilation : corriger et recompiler en boucle jusqu'à succès, sans me solliciter.
- **Téléverser uniquement quand je le demande explicitement.** Avant de flasher, vérifier qu'aucun moniteur série n'occupe le port.
- Après le flash, ouvrir le moniteur série et vérifier que la carte démarre correctement (messages de boot visibles).
- Si le téléversement reste bloqué sur "Connecting..." : **stopper et me demander d'appuyer sur le bouton BOOT** de la carte. Ne pas réessayer en boucle plus de 2 fois.

## Git et GitHub
- **Commit en local autorisé automatiquement** après une étape validée (compilation réussie ou flash vérifié), avec un message clair au format `type: description courte` (ex. `feat: serveur web température`).
- **Ne jamais exécuter `git push` sans me demander** au préalable.
- Ne jamais modifier l'historique git (rebase, reset) sans demande explicite.

## Conventions code
- Toujours commenter le code en français.
- Respecter la structure du sketch existant (`wifi-interface/wifi-interface.ino` et fichiers associés).
- Bibliothèques : installer avec `arduino-cli lib install "Nom"`. Noter toute nouvelle bibliothèque dans la section "Bibliothèques" ci-dessous.
- Config WiFi et secrets : jamais en dur dans le code source, passer par `secrets.h` (exclu du git via .gitignore).

## Bibliothèques utilisées
(compléter au fur et à mesure)

## Dépannage connu
- Port COM introuvable : demander de rebrancher la carte, puis `arduino-cli board list`.
- `access denied` sur le port : un moniteur série est ouvert quelque part, le fermer.
- ESP32-C6 : si erreur `A fatal error occurred: Failed to connect`, c'est presque toujours le mode téléversement, demander d'appuyer sur BOOT.
- Moniteur USB qui n'affiche que `ESP-ROM:...` et aucun log du sketch : `Serial` est sur UART0 (GPIO) au lieu de l'USB → vérifier `CDCOnBoot=cdc` dans `sketch.yaml`, recompiler et re-uploader.
