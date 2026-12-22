# Historique des versions

## V44 · 22 décembre 2026 · Allègement et fluidité
- **Textures de roche refaites.** L'image intégrée en V41 était abîmée : un bandeau rose en bas de la couleur et des bandes sur la carte de relief. Ça se voyait sur tous les filtres Paper (Fluted Glass, Water, Halftone, Lens Distortion, Image Dithering) et sur les Matières. La couleur est maintenant une partie saine de Rock Face (Poly Haven, CC0), en 512 px et raccordable. Les cartes de relief et de matière sont recalculées à partir d'elle.
- **Projection : 4,7 Mo → 1,7 Mo.** Le chargement passe d'environ 12 s à 2 s sur une machine sans carte graphique.
- **Console : 2,4 Mo → 1,6 Mo.** Les vignettes sont recompressées, et celles des filtres Paper sont refaites avec la nouvelle roche.
- **Résolution automatique** : sous 48 images par seconde, la résolution de rendu baisse par paliers jusqu'à 50 %, puis remonte quand c'est fluide. Netteté de sortie plafonnée à 1,5 pixel par point d'écran.
- README complet refait, et ce fichier d'historique.

## V43 · 22 décembre · Paper, paramètres par case, dessin de formes
30 shaders Paper (Gem Smoke, Heatmap, Liquid Metal, Fluted Glass…) avec leurs préréglages, et Braise propre à project.io. Paramètres et plages par case. Dessin de formes (tracé libre, polygone, évider, découpe, suivre le contour). Filtres Paper en FX.

## V41 · 21 décembre · Grille mobile et 21 visuels
99 visuels dans le séquenceur : dégradés Minimal, trames Dither, matières rocheuses, champ ASCII, adaptations Shadertoy (marquées NC), Voile. Plages Fixe / Plage par paramètre. La V41.1 sécurise la prévisualisation mobile.

## V40 · 21 décembre · MilkDrop dans le séquenceur
35 presets MilkDrop disponibles comme cases.

## V39 · 21 décembre · Séquenceur mobile
Séquenceur à 8 cases et 4 séquences A à D, prévisualisation privée sur le téléphone.

## V38 · 20 décembre · Multi-surfaces
Jusqu'à 6 faces (carré, rectangle, triangle, trapèze, forme libre), masques noirs, démo cube, et un visuel par face.

## V35 · 20 décembre · Projection sans interface
La projection démarre sans aucun texte. La télécommande devient une console mobile. 12 nouveaux shaders.

## V33 · 20 décembre · project.io
Nouveau nom, dépôt GitHub, télécommande par internet (QR code, code à 4 caractères, pad, gyroscope, micro du téléphone).

## V1 à V32 · 20 décembre · Lumen Live
Mapping 4 coins, scènes, auto, vivant, couleurs et bicolores, miroirs et flips, kaléidoscope, contraste, 20 effets combinables, 20 shaders ISF, MilkDrop. Les fichiers de ces versions sont dans le dossier Drive « Lumen Live ».
