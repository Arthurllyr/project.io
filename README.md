# project.io V38 – prototype de mapping

1. Décompresse le dossier et ouvre index.html dans Chrome avec WebGL 2. Appuie sur F pour caler à la taille de projection définitive.
2. Appuie sur H puis clique sur Multi · surfaces et Démo cube. Le cube remplace le plan courant. Annuler restaure le précédent.
3. Déplace un sommet avec Maj pour entraîner les sommets communs. Alt suspend l’aimant. Déplace la barre d’outils avec ↕.
4. Appuie sur O pour ouvrir la console locale. Dans Map, touche la face sur le plan puis une vignette. Le changement de shader dure 450 ms. Les réglages Fill, Line, Glow et Tracé agissent sur la face sélectionnée.
5. Redonne le focus à la projection puis appuie sur H. Les poignées, numéros, commandes et le curseur disparaissent. B commande le noir.

## Construire son propre volume

Depuis le cadre simple initial, active Multi · surfaces et trace une face à quatre points dans le sens horaire en commençant en haut à gauche. Le premier tracé remplace le cadre provisoire. Chaque quadrilatère convexe corrige la perspective. Pour un triangle ou une découpe, utilise Polygone et termine par Entrée. Les polygones découpent une image ajustée à leur rectangle englobant. Les masques éteignent les zones de recouvrement. Maximum de six faces et seize formes en comptant les masques.

Les faces peuvent reprendre le mix A/B, partager son cadrage global ou lire un shader individuel parmi les 43 premières sources. Les effets de sortie A/B ne sont pas tous appliqués aux shaders individuels. Le plan est mémorisé dans le navigateur et dans l’export du projet. Les scènes partagent le même plan. Sauvegarde le projet avant de changer de machine.

## Téléphone

Héberge les deux pages V38 dans le même dossier HTTPS. Sur la projection hébergée, ouvre les commandes avec H puis le QR avec Q. Une ouverture locale renvoie au site public pour le QR. Pour tester hors publication, utilise O sur ordinateur. Vérifie la fluidité sur la machine de diffusion et baisse la qualité si nécessaire.

## Fonctions héritées

## Test des flips

Dans Lib, sélectionne WaveLines sur A. Dans FX, compare Flip H, Flip V, Flip HV et Carré. Éclaircir garde la valeur maximale de chaque canal. Écran intensifie les croisements lumineux. Moyenne atténue les superpositions. X parcourt aussi les géométries au clavier. Cette fusion est indépendante du mixage A/B.

## SEQ

En paysage, choisis le pattern A et laisse 16 pas, division 1/16, 120 BPM. Touche les pas 1, 5, 9 et 13 de Zoom puis Play. Un tour dure deux secondes. Efface la ligne ou appuie sur Stop pour retrouver le rendu de base. Si tu veux une impulsion lumineuse, utilise explicitement la ligne Pulse. Le bouton Pulse permanent reste indépendant.

- Sélectionne une piste par son nom. Appui court pour activer ou supprimer un pas. Maintiens une case puis utilise le curseur pour modifier sa valeur. En mode dessin, la hauteur du doigt dans la case règle la valeur. En 32 pas, fais défiler horizontalement la grille.
- Les cases vides laissent le réglage de base. Dim à 0 éteint le rendu. Couleur utilise les modes 0 à 12. Shader sélectionne une des 43 sources intégrées sur A et la laisse active jusqu’au changement suivant. Mix s’applique quand B est chargé. Une source déjà sur B est ignorée sur A.
- Mute, Solo, probabilité, hasard et effacement concernent la ligne sélectionnée. Swing décale le deuxième pas de chaque paire. Chaîne enchaîne les huit patterns A à H, même vides.
- Rec pendant la lecture inscrit les mouvements de master, couleur, curseur A/B et choix du shader, ainsi que les pressions Zoom, Glitch, Miroir, Inversion, Noir et Pulse. La grille est quantifiée au pas courant. Option + 0 lance ou arrête la lecture au clavier.
- Horloge interne au TAP ou au BPM. Audio suit les attaques du micro de l’ordinateur. MIDI suit les messages Clock, Start, Continue et Stop. Sur la TR-8S, activer l’envoi de l’horloge et du transport. Utiliser une seule source de clock.

## Live et réglages

- Live propose 8 banques de 16 scènes. Les touches 1 à 9 rappellent les premières mémoires de A. Les Punch FX sont momentanés. Freeze suspend le temps des shaders, sans figer la webcam ni le moteur MilkDrop.
- Lib regroupe les 43 générateurs avec des aperçus animés précalculés. Les aperçus sont indicatifs pour les sources à texture ou à mémoire. Les favoris sont locaux au navigateur de commande. Pour accéder aux presets supplémentaires, lancer MilkDrop avec W et attendre leur chargement. MilkDrop a sa propre réactivité audio.
- Audio démarre sur Libre. Organique module la rotation et la vitesse lentement. Réactif applique les transformations fréquentielles. Rythmique lie la vitesse au BPM. FX permet d’activer séparément Pulse et de régler son intensité. Un shader peut avoir des oscillations propres.
- Mix propose huit transitions. Avec un seul deck, règle une durée en temps ou en secondes. Avec deux decks, déplace le curseur. Le mode Fondu donne un mixage A/B linéaire.
- Set affiche la résolution interne et les FPS et règle la qualité. Pour MIDI Learn, active H puis L sur la projection, accorde l’accès dans un navigateur compatible Web MIDI, puis sélectionne une action dans Set. Le retour de note est envoyé aux sorties de même nom. Les protocoles de LEDs propriétaires ne sont pas inclus.
- Exporte ton show avant une modification importante. Le JSON contient les scènes, noms, patterns, tempo, transitions et affectations MIDI. Le calage, les favoris, médias, packs externes et shaders personnalisés restent locaux. Conserve les mêmes sources lors du transfert. L’import remplace les mémoires après confirmation. Les changements sont enregistrés dans le navigateur de projection.
- Les effets de flash et de stroboscope peuvent produire des éclairs intenses. Vérifie le rendu avant diffusion.

## Touches

Les panneaux sont accessibles après H. O ouvre la console et L active le MIDI.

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
`X`  | miroir horizontal, vertical, les deux, puis flip horizontal, vertical, complet (fusion réglable dans FX), flip carré (4 images), normal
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

- V36 – Orbit, Oil Film, Transit, Prism, Light Curtain et Vault. Voir [le registre des sources](SOURCES.md).
  * 12 nouveautés V35 avec réglages mémorisables par scène – Topography, Moiré, Curl Flow, Caustics, Kinetic Grid, Silk, Laser Plane, Point Cloud, Shutters, Extrusion, Lissajous et Reaction.
  * 5 shaders maison : Plasma, Kaléido, Anneaux, Fumée, Étoiles.
  * 20 shaders de la galerie ISF (editor.isf.video), avec leurs auteurs crédités dans l'aide : Hoop Dreams, Black Hole Sun, Cloud Eleven, Cloud Vortex, Cosplay, Space Ghost, Linescape, Color Diffusion Flow, Liquid Metal, z33d+, Seascape, Cloudy Shapes, WaveLines, Vector From Hell, Menger Journey, Ultimate Kali Circuits, Dodecahedron, Jazz Universe, Life, Cosmic Flare.
  * MilkDrop avec Butterchurn (licence MIT) : 100 presets intégrés, 395 quand on est en ligne.

## Fichiers

  * `index.html` : l'appli complète (shaders, effets, MilkDrop intégré).
  * `remote.html` : la télécommande téléphone.


## Suite prévue

  * Profils de contrôleurs MIDI.
  * Plusieurs polygones et masques (clic pour chaque point, clic droit pour fermer).
  * Version pour vidéoprojecteur connecté.
  * Chargement des shaders Shadertoy en direct (demande un relais, Shadertoy bloque les appels depuis d'autres sites).

