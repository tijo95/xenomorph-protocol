# XÉNOMORPH PROTOCOL

Shoot'em up spatial top-down, en français, dans **un seul fichier HTML autonome** — aucun serveur, aucune dépendance : tous les graphismes sont intégrés en base64. Double-cliquez sur `index.html` et jouez.

**▶ Jouer en ligne : https://tijo95.github.io/xenomorph-protocol/** (sur ordinateur comme sur mobile — support tactile inclus)

## Gameplay

- Vagues de xénomorphes progressives dans un monde ouvert (2600×2600)
- 6 types d'ennemis aux comportements distincts : drones, coureurs, cracheurs, brutes, splitteurs, lingues
- **3 boss « Gardiens » différents, 3 phases chacun** (sprite qui évolue, patterns de tir dédiés) : CRIMO (rouge), SAPHIR (bleu), SPORE (vert)
- Power-ups : réparation, bouclier, pulse EMP, armes temporaires (spread, rapid, lance)
- Combo de score, dash avec invulnérabilité brièveté, radar, meilleur score local

## Contrôles

| Entrée | Action |
|---|---|
| ZQSD / WASD / ←↑↓→ | se déplacer |
| Souris | viser — clic maintenu : tirer |
| Espace | impulsion (dash) |
| P / Échap | pause · M : son |
| **Manette Xbox** (API Gamepad) | stick G : bouger · stick D : viser (tir auto à fond) · RT/LT : tirer · A : dash · START : pause · BACK : son — vibration incluse |
| Tactile (mobile) | joystick virtuel + visée/tir automatiques |

## Assets — crédits

Tous les graphismes sont des **CC0 / domaine public**, vérifiés sur [OpenGameArt.org](https://opengameart.org) :

- **« Space Shooter Redux »** — Kenney.nl (vaisseaux, ennemis, power-ups)
- **« SpaceShip Boss Set »** (boss multi-phases)
- **« Explosion sprite »** (animation 32 frames)
- **« Seamless Space Backgrounds »** — Screaming Brain Studios (nébuleuse « Blue Nebula 1 »)

Les fichiers sources originaux sont archivés dans [`assets/`](assets/) (voir `assets/LISEZ-MOI.txt`). L'ancien pack (Alien Spaceship Sprite Pack, CC0) est conservé pour archive.

## Technique

- `index.html` : jeu complet (~417 Ko), sprites PNG quantifiés 255 couleurs encodés en base64
- Canvas 2D, boucle `requestAnimationFrame`, aucun framework
- Sauvegarde locale : `xenomorph-protocol-ancien-pack.html.bak` (version initiale, exclue du dépôt)

---

## Android (APK)

**📱 Télécharger : https://github.com/tijo95/xenomorph-protocol/releases/latest/download/xenomorph-protocol.apk**

L'application Android est un conteneur TWA généré via PWABuilder. Le
fichier de vérification `/.well-known/assetlinks.json` est servi par le
dépôt utilisateur `tijo95.github.io` (à la racine de l'origine, pas sous
`/xenomorph-protocol/`). La clé de signature est conservée localement dans
`android/` — jamais dans git.

---

Développé avec Iris (Hermes Agent) — décembre 2026.