# project.io V43 • Paper et mapping

## Dessiner une forme

Dans une case, ouvre Shader puis Dessiner une forme. Trace au doigt ou à la souris. En mode Polygone, place les sommets et ferme le tracé. Ajuster permet de déplacer la forme par son intérieur ou de reprendre un sommet. Évider soustrait le prochain tracé. Tu peux combiner jusqu’à 24 formes sur la grille 16/9.

Avec Gem Smoke, Heatmap et Liquid Metal, Suivre le contour remplace le logo importé par le dessin. Découper le visuel garde seulement les zones orange, sur tous les visuels. Applique, vérifie la prévisualisation puis enregistre la case. Le calage des faces reste indépendant. Si tu changes de shader, le dessin devient une découpe. Pour réactiver le contour sur un shader compatible, ouvre Modifier le dessin et applique Suivre le contour.

## Essai sur ordinateur

Décompresse le dossier. Pour une prévisualisation fiable, sers les fichiers ensemble depuis un serveur local. Par exemple, dans ce dossier, lance `python3 -m http.server 8430 --bind 127.0.0.1` puis ouvre http://127.0.0.1:8430/index.html dans Chrome avec WebGL 2. Appuie sur H puis O. Autorise l’ouverture de la console si nécessaire. Sur téléphone, les deux pages doivent être publiées ensemble en HTTPS. Depuis la projection hébergée, H puis Q donne le QR de la télécommande. Le QR d’un fichier local peut pointer vers une version publique antérieure.

## Préparer Gem Smoke

1. Dans une case, ouvre Visuels puis Paper et sélectionne Gem Smoke. Le preset Fire est chargé d’office.
2. Dans Shader, essaie Braise pour la variante rouge et jaune. Choisis Diamond ou importe un logo sur fond transparent. Les images importées sont réduites pour le transfert. L’enregistrement envoie une copie à l’ordinateur de projection.
3. Dans Shader, touche Fixe pour définir une plage. Choisis le minimum, le maximum et la durée de l’aller en mesures. Le retour dure autant. Motion règle le sens et la vitesse globale de la case.
4. Dans Couleur, modifie les teintes natives, leur nombre et leur opacité selon le shader. Les grandes touches recolorent toute la sortie. Une deuxième touche crée un dégradé selon la luminosité. Original rétablit les couleurs du shader.
5. Dans FX, ajoute éventuellement un filtre Paper au visuel. Un seul filtre Paper à la fois, en plus des autres traitements. Enregistre la case.

## Caler plusieurs volumes

Passe d’abord la projection au format de diffusion. H affiche les outils. Active Multi · surfaces. Ajoute jusqu’à six faces lumineuses. Utilise + Carré, + Rectangle, + Triangle ou + Trapèze. Pour une forme libre, clique les sommets puis Fermer. Un quadrilatère convexe permet la correction de perspective. Un polygone découpe son cadre englobant.

Glisse le centre pour déplacer, un sommet pour déformer. La molette ou Taille +/− agrandit ou réduit. Maj + molette agit sur la largeur, Alt + molette sur la hauteur. Dupliquer conserve les réglages. Les masques noirs découpent les surfaces. H cache les outils. Les points sont normalisés et suivent les changements de format d’écran.

Sur la télécommande, ouvre Mapping et touche une face. Choisis un shader direct, une case enregistrée ou une séquence A à D. Une case liée suit ses modifications. Pour deux Gem Smoke différents, prépare A1 et A2, puis affecte une case à chaque carré. Une case supprimée ne fournit plus de remplissage. Pour une composition continue sur plusieurs faces, choisis Canvas A/B.

## Limites de cette version

Les presets MilkDrop utilisent un moteur partagé et ne sont pas assignables comme cases indépendantes sur les faces. Utilise Clone A/B pour afficher leur sortie principale. Les effets temporels à historique partagé et certains effets d’analyse restent réservés au rendu principal. Les miniatures sont indicatives. Les performances dépendent du GPU et du nombre de visuels différents. Vérifie le débit sur le matériel du spectacle. Les images restent tributaires du quota du navigateur. Exporte ton projet avant de changer de machine.

Les trois visuels marqués NC sont réservés aux usages non commerciaux sauf accord des auteurs. Consulte SOURCES.md pour les crédits et les autres licences.
