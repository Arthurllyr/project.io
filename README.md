# project.io

Outil de vidéo-mapping et de VJ en WebGL 2. On ouvre une page dans Chrome, on cale une ou plusieurs surfaces sur un mur, une fenêtre ou des volumes, et des visuels animés s'y affichent en perspective. Ils réagissent au son, suivent le tempo et se pilotent depuis un téléphone.

- **Projection** : https://arthurllyr.github.io/project.io/
- **Console téléphone** : https://arthurllyr.github.io/project.io/remote.html
- Le projet s'appelait Lumen Live jusqu'à la V32. Le nom vient de « projection ».

Version actuelle : **V44**. L'historique est dans [CHANGELOG.md](CHANGELOG.md), les crédits et licences dans [SOURCES.md](SOURCES.md).

---

## 1. Préparer une projection

1. Sur l'ordinateur relié au vidéoprojecteur, ouvre la projection dans **Chrome**. Appuie sur **F** pour le plein écran.
2. Accepte le micro : les visuels suivent le son ambiant. Sans micro, tout suit le tempo, à caler en tapant **T**.
3. Appuie sur **H** pour afficher les réglages et cale les quatre poignées jaunes sur les coins de la surface. **R** remet les coins. **Alt** + glisser fait un réglage fin.
4. Pour plusieurs surfaces, voir la partie 4, Mapping.
5. Relie le téléphone (partie 2), puis appuie de nouveau sur **H** ou touche **Passer en live** sur le téléphone. Plus rien ne s'affiche sur la projection : ni poignées, ni texte, ni curseur.

Au démarrage, la projection affiche WaveLines magenta, sans aucun texte.

## 2. Relier le téléphone

1. Sur la projection, **H** puis **Q** : un QR code et un code à 4 caractères s'affichent.
2. Scanne le QR code avec l'appareil photo du téléphone, ou ouvre la console et tape le code.
3. Pour tester sans téléphone, **H** puis **O** ouvre la console dans une fenêtre du même ordinateur.

La liaison passe par internet (WebRTC via PeerJS). Les deux pages doivent venir de la même version publiée. Un QR code généré depuis un fichier local renvoie au site public, qui peut servir une autre version.

## 3. La console téléphone

### Le séquenceur

- **Quatre séquences A à D** de **8 cases** chacune. Chaque case est un visuel avec ses réglages et sa durée en mesures. Une mesure vaut quatre temps.
- **Lecture** : normale, inverse, aller-retour ou aléatoire. **Pause** fige l'ordre des cases, mais le visuel continue de bouger.
- **Vitesse de la grille** : de ¼ à ×8. **Tap** règle le tempo. Le curseur règle la luminosité. **Blackout** coupe l'image.
- Maintiens une case pour la dupliquer, la désactiver ou la supprimer. Glisse une case sur une autre pour les échanger. Il faut garder au moins une case active.

### Éditer une case

Touche une case (ou le **+** d'une case vide). L'aperçu en haut tourne sur le téléphone.

| Onglet | Rôle |
|---|---|
| **Visuels** | choisir la source : Paper, Toy, Minimal, Matières, MilkDrop, favoris ★ |
| **Shader** | préréglages et paramètres du visuel, import d'image, **Dessiner une forme** |
| **Couleur** | teintes natives, dégradé selon la luminosité, ou **Original** |
| **Motion** | vitesse et sens du visuel |
| **FX** | effets de sortie et un filtre Paper |
| **Durée** | longueur de la case et transition d'entrée (au plus la moitié de la case) |

**Enregistrer** valide la case, la croix abandonne les changements.

**Plages automatiques** : sur un paramètre, passe de **Fixe** à **Plage**, puis choisis un minimum, un maximum et la durée de l'aller en mesures. Le retour dure autant. Par exemple, sur Dither Sphere, une trame de 3 à 9 px sur 4 mesures.

**Dessiner une forme** (Shader) : trace au doigt, ou place des sommets en mode Polygone. **Ajuster** déplace une forme ou un sommet. **Évider** retire le tracé suivant. Tu peux combiner jusqu'à 24 formes. **Découper le visuel** ne garde que l'intérieur des formes. Sur Gem Smoke, Heatmap et Liquid Metal, **Suivre le contour** remplace le logo par le dessin.

### Exemple : Gem Smoke

1. Visuels, Paper, **Gem Smoke** : le preset Fire est chargé d'office.
2. Dans Shader, essaie **Braise** (rouge et jaune). Choisis **Diamond** ou importe un logo sur fond transparent.
3. Dans Couleur, ajuste les teintes. Dans FX, ajoute un filtre Paper si tu veux, puis **Enregistrer**.

## 4. Mapping de plusieurs surfaces

1. Passe la projection au format de diffusion (**F**), puis **H** et **Multi · surfaces**.
2. Ajoute jusqu'à **6 faces** : + Carré, + Rectangle, + Triangle, + Trapèze, ou une forme libre (clique les sommets puis **Fermer**). Un quadrilatère convexe corrige la perspective. Un polygone découpe son cadre.
3. Glisse le centre pour déplacer une face, un sommet pour la déformer. La molette agrandit ou réduit, **Maj** + molette agit sur la largeur et **Alt** + molette sur la hauteur. **Maj** entraîne les sommets communs, **Alt** coupe l'aimant. **Démo cube** donne un exemple.
4. Des **masques noirs** cachent les zones de recouvrement. **Dupliquer** garde les réglages.
5. Sur la console, **◇ Map** : touche une face, puis donne-lui un shader, une case ou une séquence A à D. **Canvas A/B** étale une seule image sur toutes les faces.

Les points sont enregistrés en proportions : ils suivent un changement de format d'écran. Le plan est gardé dans le navigateur et dans l'export du projet.

## 5. Clavier de la projection

| Touche | Action |
|---|---|
| `H` | afficher / cacher les réglages |
| `F` | plein écran |
| `Q` | QR code de la console téléphone |
| `O` | console sur le même ordinateur |
| `?` | aide |
| `1` à `9` | rappeler une scène · `Alt` + chiffre : l'enregistrer (`Option` sur Mac) |
| `←` `→` | visuel précédent / suivant |
| `↑` `↓` | vitesse · `=` : vitesse normale |
| `A` | auto au hasard · `Maj` + `A` : auto sur mes scènes · `N` : toutes les 4, 8 ou 16 mesures |
| `E` | vivant : doux, marqué, arrêté |
| `C` | couleurs et bicolores (`Maj` + `C` : retour) · `G` : palette suivante |
| `D` | contraste |
| `X` | miroirs et flips · `J` : kaléidoscope |
| `Y` | effets (`Maj` + `1` à `9` pour les neuf premiers) |
| `V` | vignette · `M` : masque rond (clic pour placer, molette pour la taille) |
| `S` | stroboscope · `B` : blackout · `T` : tempo |
| `W` | MilkDrop |
| `K` | webcam : affichée, puis invisible et pilote les visuels, puis coupée |
| `P` | coller un shader Shadertoy ou ISF · `0` : dernier collé |
| `R` | remettre les coins |

## 6. Fluidité et poids

- **Résolution automatique** : la projection mesure sa fluidité en continu. Sous 48 images par seconde pendant 2 secondes, elle baisse la résolution de rendu par paliers (jusqu'à 50 %). Elle remonte toute seule après 8 secondes fluides. La console affiche la résolution et les images par seconde.
- La netteté de la sortie est plafonnée à 1,5 pixel par point d'écran, et la taille de rendu à 1600 px de côté.
- Les visuels lourds (Seascape, Cloud Eleven, Menger Journey…) sont rendus en demi-résolution.
- **Poids** : 1,7 Mo pour la projection et 1,6 Mo pour la console (contre 4,7 Mo et 2,4 Mo en V43). Les textures de roche sont passées en 512 px et les vignettes de la console ont été recompressées.
- Teste toujours sur la machine du spectacle, avec le nombre de faces et de visuels prévus.

## 7. Hors ligne

Télécharge `index.html` et ouvre-le dans Chrome. Pour la console sur le même ordinateur, sers les fichiers ensemble :

```
python3 -m http.server 8430 --bind 127.0.0.1
```

puis ouvre http://127.0.0.1:8430/index.html, **H** puis **O**. La liaison avec le téléphone et les presets MilkDrop en plus demandent internet.

## 8. Limites connues

- MilkDrop n'a qu'un seul moteur. Une face ne peut pas avoir son propre preset : utilise **Clone A/B** pour reprendre la sortie principale.
- Les effets à mémoire (écho, delay RGB) et certains effets d'analyse ne s'appliquent qu'au rendu principal.
- **Paper Texture** est un fond clair : en projection, c'est presque un écran blanc.
- Les images importées dépendent de la place disponible dans le navigateur. **Exporte le projet** avant de changer de machine.
- Pas encore testé en conditions réelles : le rendu sur 3 à 6 faces, et la reconnexion d'un vrai téléphone.

## 9. Licences

- Les visuels marqués **NC** (Atmosphere, Canyon, Passage) sont sous CC BY-NC-SA 4.0 : à écarter d'une prestation payée sans l'accord des auteurs.
- Paper Shaders est sous Apache 2.0 (voir `Paper-LICENSE.txt` et `Paper-NOTICE.txt`), Butterchurn sous MIT.
- Tous les crédits sont dans [SOURCES.md](SOURCES.md).

## Fichiers

| Fichier | Rôle |
|---|---|
| `index.html` | la projection : rendu, mapping, effets, MilkDrop |
| `remote.html` | la console téléphone : séquenceur, édition des cases, mapping |
| `SOURCES.md` | crédits et licences |
| `CHANGELOG.md` | historique des versions |
