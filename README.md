# project.io · V35

[Ouvrir la projection](https://arthurllyr.github.io/project.io/) · [Télécommande](https://arthurllyr.github.io/project.io/remote.html)

Outil de vidéo-mapping et de VJing en WebGL 2. La projection démarre directement sur **Topography**, sans commandes, curseur ni messages. Le projet s'appelait Lumen Live jusqu'à la V32.

## Préparer une projection

1. Sur l'ordinateur relié au vidéoprojecteur, ouvre la projection dans Chrome. Appuie sur **F** pour passer en plein écran.
2. Appuie sur **H** pour afficher les réglages. Accepte le micro si tu veux que les visuels suivent le son ambiant. Sans micro, tape le tempo avec **T**.
3. Place les quatre poignées jaunes aux coins de la surface. En mode réglages, **?** affiche l'aide, **Y** les effets et **P** l'import de shader. **R** réinitialise les coins.
4. Si tu utilises un téléphone, appuie sur **Q** pendant les réglages et scanne le QR code. Tu peux aussi ouvrir la télécommande et saisir le code de quatre caractères.
5. Appuie de nouveau sur **H** ou touche **Passer en live** sur le téléphone. Les panneaux restent masqués pendant le jeu. **B** déclenche ou annule le blackout.

Pour jouer hors ligne, télécharge index.html et ouvre-le sur ordinateur. La télécommande utilise PeerJS et WebRTC et demande une connexion Internet, tout comme les presets MilkDrop supplémentaires.

## Jouer au téléphone

- **Live** – vitesse, luminosité générale et neuf scènes. Touche Enregistrer puis choisis une case pour mémoriser le rendu.
- **Sources** – sélection directe parmi 37 shaders. Les douze premiers sur la télécommande disposent de réglages d'échelle, densité, chaos et sensibilité audio. Variation change le motif. Réinitialiser restaure les paramètres du shader.
- **Couleur** – palettes et modes de coloration.
- **Effets** – combine les effets, tire une combinaison au hasard ou coupe-les tous.
- **XY** – pilote le mouvement au doigt ou au gyroscope. Le micro du téléphone transmet le niveau sonore uniquement.

TAP, strobe et blackout restent accessibles dans chaque onglet. En cas de déconnexion, reconnecte la télécommande avec le code du projecteur.

## Touches
Touche  | Action
--- | ---
`1` à `9`  | rappeler une scène (fondu)
`Alt` + `1` à `9`  | enregistrer la scène actuelle (`Option` sur Mac)
`←` `→`  | shader (ou preset MilkDrop) précédent / suivant
`↑` `↓`  | vitesse ; `=` la remet à 1
`A`  | auto : change au hasard, calé sur le tempo
`Maj` + `A`  | auto sur mes scènes 1 à 9, au hasard
`N`  | auto toutes les 4, 8 ou 16 mesures
`E`  | mode vivant : doux, puis marqué, puis arrêté
`C`  | couleurs : normal, bicolore palette, six bicolores éclairage (cyan / rouge, magenta / cyan, bleu / ambre, violet / orange, rose / vert menthe, rouge / bleu), recolor, inversion, saturé, thermique, noir et blanc ; `Maj` + `C` revient en arrière
`G`  | palette suivante (dégradés bicolores)
`D`  | contraste : fort, très fort, aucun, léger
`X`  | miroir horizontal, vertical, les deux, puis flip horizontal, vertical, complet (image retournée superposée à 50 %), flip carré (4 images), normal
`J`  | kaléidoscope : 6 branches, 12 branches tournant, coupé
`Y`  | page des effets (transparente, sur le côté)
`Maj` + `1` à `9`  | allumer / éteindre les neuf premiers effets
`V`  | vignette, 3 niveaux
`M`  | masque rond, 3 niveaux (clic pour placer, molette pour la taille)
`S`  | stroboscope calé sur le tempo
`B`  | blackout
`T`  | taper le tempo
`W`  | MilkDrop (presets façon Winamp)
`K`  | webcam : affichée, puis invisible et pilote les shaders avec tes mouvements, puis coupée
`Q`  | télécommande téléphone
`P`  | coller un shader Shadertoy ou ISF ; `0` le rappelle
`R`  | remettre les coins
`H`  | basculer entre réglages et live
`F`  | plein écran
`?`  | aide

## Effets (`Y`)

Ils se combinent entre eux, avec les couleurs, le miroir et le contraste, et marchent aussi sur MilkDrop.

  * Trames : points, lignes, hachures, pixels
  * Displace : ondulation, displace, tourbillon, verre cassé
  * Temps : glitch, delay RGB (calculé avant les couleurs, donc teinté par `C`), écho
  * Style et texture : contours néon, postérisation, halo, grain film, écran CRT
  * Analyse : blob tracker, plexus, champ de vecteurs, HUD viseur

## Contenu
  * 12 nouveautés V35 avec réglages mémorisables par scène – Topography, Moiré, Curl Flow, Caustics, Kinetic Grid, Silk, Laser Plane, Point Cloud, Shutters, Extrusion, Lissajous et Reaction.
  * 5 shaders maison : Plasma, Kaléido, Anneaux, Fumée, Étoiles.
  * 20 shaders de la galerie ISF (editor.isf.video), avec leurs auteurs crédités dans l'aide : Hoop Dreams, Black Hole Sun, Cloud Eleven, Cloud Vortex, Cosplay, Space Ghost, Linescape, Color Diffusion Flow, Liquid Metal, z33d+, Seascape, Cloudy Shapes, WaveLines, Vector From Hell, Menger Journey, Ultimate Kali Circuits, Dodecahedron, Jazz Universe, Life, Cosmic Flare.
  * MilkDrop avec Butterchurn (licence MIT) : 100 presets intégrés, 395 quand on est en ligne.

## Fichiers

  * `index.html` : l'appli complète (shaders, effets, MilkDrop intégré).
  * `remote.html` : la télécommande téléphone.


## Suite prévue

  * Contrôleur MIDI.
  * Plusieurs polygones et masques (clic pour chaque point, clic droit pour fermer).
  * Version pour vidéoprojecteur connecté.
  * Chargement des shaders Shadertoy en direct (demande un relais, Shadertoy bloque les appels depuis d'autres sites).

