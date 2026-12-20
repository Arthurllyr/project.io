# project.io

Outil de vidéo-mapping et de VJ qui tient dans un seul fichier HTML. Rien à installer : on ouvre la page, on cale un quadrilatère sur une fenêtre, un mur ou une façade en tirant ses quatre coins, et des shaders animés s'y affichent en perspective. Tout se joue au clavier, et un téléphone peut servir de télécommande.

- **Appli** : https://arthurllyr.github.io/project.io/
- **Télécommande téléphone** : https://arthurllyr.github.io/project.io/remote.html

Le nom vient de « projection ». Le projet s'appelait Lumen Live jusqu'à la V32.

## Démarrer

1. Ouvre l'appli dans Chrome sur l'ordi relié au projecteur.
2. Autorise le micro : le son ambiant fait réagir les visuels. Sans son, tout suit le tempo (120 BPM, tape `T` en rythme pour le caler).
3. Tire les quatre poignées jaunes sur les coins de la surface.
4. `H` cache les commandes, `F` passe en plein écran.

L'appli marche aussi hors ligne : enregistre la page (ou télécharge `index.html`) et ouvre le fichier. Hors ligne, il manque seulement la télécommande et les presets MilkDrop en plus.

## Télécommande téléphone

1. Sur l'ordi, appuie sur `Q` : un QR code et un code à 4 lettres s'affichent.
2. Scanne le QR code avec l'appareil photo du téléphone. La télécommande s'ouvre dans le navigateur et se relie toute seule. Sinon, ouvre `remote.html` et tape le code.
3. En haut, « relié à l'ordi » s'affiche.

Sur le téléphone :

- **Pad chaos** : glisse le doigt, le shader suit la position.
- **TAP** : tempo. Flèches : shader précédent et suivant.
- **Gyroscope** : pencher le téléphone fait comme le pad.
- **Micro du tél.** : n'envoie que le niveau sonore à l'ordi, jamais le son. Utile quand le micro de l'ordi est loin de la musique.
- Boutons de jeu (vivant, auto, couleurs, miroir, kaléido, contraste, vignette, strobe, blackout, vitesse, MilkDrop, webcam), scènes 1 à 9 (case « enregistrer » pour sauver), et les 20 effets.

Les deux appareils passent par internet (WebRTC via le service gratuit PeerJS). Le code reste le même pour un ordi donné, donc la télécommande se reconnecte toute seule si l'ordi recharge la page.

## Touches

| Touche | Action |
|---|---|
| `1` à `9` | rappeler une scène (fondu) |
| `Alt` + `1` à `9` | enregistrer la scène actuelle (`Option` sur Mac) |
| `←` `→` | shader (ou preset MilkDrop) précédent / suivant |
| `↑` `↓` | vitesse ; `=` la remet à 1 |
| `A` | auto : change au hasard, calé sur le tempo |
| `Maj` + `A` | auto sur mes scènes 1 à 9, au hasard |
| `N` | auto toutes les 4, 8 ou 16 mesures |
| `E` | mode vivant : doux, puis marqué, puis arrêté |
| `C` | couleurs : normal, bicolore palette, six bicolores éclairage (cyan / rouge, magenta / cyan, bleu / ambre, violet / orange, rose / vert menthe, rouge / bleu), recolor, inversion, saturé, thermique, noir et blanc ; `Maj` + `C` revient en arrière |
| `G` | palette suivante (dégradés bicolores) |
| `D` | contraste : fort, très fort, aucun, léger |
| `X` | miroir horizontal, vertical, les deux, puis flip horizontal, vertical, complet (image retournée superposée à 50 %), flip carré (4 images), normal |
| `J` | kaléidoscope : 6 branches, 12 branches tournant, coupé |
| `Y` | page des effets (transparente, sur le côté) |
| `Maj` + `1` à `9` | allumer / éteindre les neuf premiers effets |
| `V` | vignette, 3 niveaux |
| `M` | masque rond, 3 niveaux (clic pour placer, molette pour la taille) |
| `S` | stroboscope calé sur le tempo |
| `B` | blackout |
| `T` | taper le tempo |
| `W` | MilkDrop (presets façon Winamp) |
| `K` | webcam : affichée, puis invisible et pilote les shaders avec tes mouvements, puis coupée |
| `Q` | télécommande téléphone |
| `P` | coller un shader Shadertoy ou ISF ; `0` le rappelle |
| `R` | remettre les coins |
| `H` | cacher les commandes et les messages |
| `F` | plein écran |
| `?` | aide |

## Effets (`Y`)

Ils se combinent entre eux, avec les couleurs, le miroir et le contraste, et marchent aussi sur MilkDrop.

- **Trames** : points, lignes, hachures, pixels
- **Displace** : ondulation, displace, tourbillon, verre cassé
- **Temps** : glitch, delay RGB (calculé avant les couleurs, donc teinté par `C`), écho
- **Style et texture** : contours néon, postérisation, halo, grain film, écran CRT
- **Analyse** : blob tracker, plexus, champ de vecteurs, HUD viseur

## Contenu

- 5 shaders maison : Plasma, Kaléido, Anneaux, Fumée, Étoiles.
- 20 shaders de la galerie ISF (editor.isf.video), avec leurs auteurs crédités dans l'aide : Hoop Dreams, Black Hole Sun, Cloud Eleven, Cloud Vortex, Cosplay, Space Ghost, Linescape, Color Diffusion Flow, Liquid Metal, z33d+, Seascape, Cloudy Shapes, WaveLines, Vector From Hell, Menger Journey, Ultimate Kali Circuits, Dodecahedron, Jazz Universe, Life, Cosmic Flare.
- MilkDrop avec Butterchurn (licence MIT) : 100 presets intégrés, 395 quand on est en ligne.

## Fichiers

- `index.html` : l'appli complète (shaders, effets, MilkDrop intégré).
- `remote.html` : la télécommande téléphone.

## Suite prévue

- Contrôleur MIDI.
- Plusieurs polygones et masques (clic pour chaque point, clic droit pour fermer).
- Version pour vidéoprojecteur connecté.
- Chargement des shaders Shadertoy en direct (demande un relais, Shadertoy bloque les appels depuis d'autres sites).
