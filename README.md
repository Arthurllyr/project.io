# project.io V40 – MilkDrop

Dans une case, touche Visuels puis MilkDrop. Choisis une vignette ou balaie l’aperçu verticalement. Enregistre pour programmer la case. Les favoris restent accessibles avec ★. Les 43 shaders précédents gardent leurs numéros.

Les presets MilkDrop utilisent leurs couleurs natives. Un seul moteur MilkDrop est partagé sur la projection. Entre deux presets, la transition utilise le mélange de Butterchurn ou une coupe. Dans une grille secondaire ou décalée, une case MilkDrop reprend la sortie principale. Pour un rendu indépendant sur chaque face, utilise les shaders classiques.

## Séquenceur mobile

Ouvre index.html dans Chrome sur ordinateur. H affiche les commandes, O ouvre la console locale. Autorise la fenêtre si nécessaire. Pour le téléphone, déploie les deux HTML V40 ensemble sur le même hébergement HTTPS, puis utilise H et Q sur cette page hébergée. Un QR produit depuis un fichier local renvoie au site public, qui peut servir une ancienne version.

## Premier essai

1. Au premier lancement, WaveLines magenta tourne sur quatre mesures sans Pulse. Sur la télécommande, touche le + de la case 02.
2. Glisse verticalement pour changer de visuel, horizontalement pour changer de palette. Double touche pour marquer un favori. Visuels donne accès à la liste et aux favoris. Le rendu WebGL est local au téléphone, avec une vignette de secours. La phase de l’animation et le son peuvent différer de la projection.
3. Choisis FX puis Durée. Une mesure vaut quatre temps. La transition d’entrée est plafonnée à la moitié de la durée de la case. Les effets changent à l’entrée. Le fondu agit sur les sources différentes.
4. Enregistrer valide la case. La croix abandonne les changements. Le liseré indique la case en cours. Les miniatures animées illustrent la source avec une teinte indicative.
5. Les flèches sélectionnent lecture normale, inverse, aller-retour ou aléatoire. Le multiplicateur s’applique à toute la grille. Pause suspend les changements de case, le shader continue de bouger. Tap règle le tempo.
6. Maintiens une case occupée pour dupliquer, désactiver ou supprimer. Garde au moins une case active. Glisse rapidement une case occupée sur une autre pour les échanger. A à D rappellent quatre grilles, aussi accessibles en balayant une case vide horizontalement.
7. Appuie sur Passer en live pour effacer les commandes de projection. Le moteur sur l’ordinateur mémorise les grilles, le mode de lecture et la vitesse. Au rechargement, il repart de la première case active de la grille sélectionnée. Les favoris restent sur le téléphone.

La roue dentée ouvre la console avancée. Le choix manuel d’un autre shader ou le démarrage du séquenceur historique suspend la grille V40. Relance-la avec Lecture. Sauvegarde le projet avant le spectacle.

## Mapping

Le losange ouvre Map. Choisis une face puis sa source. La séquence active sans décalage reprend le mix complet. Une autre grille ou une face décalée joue les sources et palettes en coupe directe, sans les effets du mix principal. Le décalage retarde le départ du compteur de la face en temps de la grille. Les faces dédiées gardent leur shader. Teste le débit sur la machine de diffusion.

1. Décompresse le dossier et ouvre index.html dans Chrome avec WebGL 2. Appuie sur F pour caler à la taille de projection définitive.
2. Appuie sur H puis clique sur Multi · surfaces et Démo cube. Le cube remplace le plan courant. Annuler restaure le précédent.
3. Déplace un sommet avec Maj pour entraîner les sommets communs. Alt suspend l’aimant. Déplace la barre d’outils avec ↕.
4. Appuie sur O pour ouvrir la console locale. Dans Map, touche la face sur le plan puis une vignette. Le changement de shader dure 450 ms. Les réglages Fill, Line, Glow et Tracé agissent sur la face sélectionnée.
5. Redonne le focus à la projection puis appuie sur H. Les poignées, numéros, commandes et le curseur disparaissent. B commande le noir.

## Construire son propre volume

Depuis le cadre simple initial, active Multi · surfaces et trace une face à quatre points dans le sens horaire en commençant en haut à gauche. Le premier tracé remplace le cadre provisoire. Chaque quadrilatère convexe corrige la perspective. Pour un triangle ou une découpe, utilise Polygone et termine par Entrée. Les polygones découpent une image ajustée à leur rectangle englobant. Les masques éteignent les zones de recouvrement. Maximum de six faces et seize formes en comptant les masques.

Les faces peuvent reprendre le mix A/B, partager son cadrage global ou lire un shader individuel parmi les 43 premières sources. Les effets de sortie A/B ne sont pas tous appliqués aux shaders individuels. Le plan est mémorisé dans le navigateur et dans l’export du projet. Les scènes partagent le même plan. Sauvegarde le projet avant de changer de machine.
