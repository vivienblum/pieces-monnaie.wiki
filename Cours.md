Détection de pièce : Hough Transform (à coder à la main)

Image entrée -> Gaussien -> Sobel H&V (gradiant) -> Seuillage -> Image binaire

Pour chaque pixel de contour, quel seraient les cercles qui passent par ce contour ?
-> Les pixels votent

Attention

Les pixels proches votent pour le même cercle avec un possible décalage. Il faut donc supprimer ces "doublon" en mettant les voisins à 0 (matrice 3D)
Incrémenter de 1/rayon pour ne pas défavoriser les petits cercles
Possibilité d'utiliser la direction du gradiant de manière intelligent : le gradiant est perpendiculaire à la tangente du cercle => La perpendiculaire passe par le centre du cercle, ce qui limite les votes possibles. Attention cependant, il faut mettre une tolérence (cad, voter dans un cône de possibilité et non directement un pixel sur la perpendiculaire)

Possibilité de réduire la taille de l'image (CV::Scale), ainsi on réduit la taille de la matrice d'accumulation et les votes possibles. Cependant attention, on peut perdre les petits cercles. De ce fait, on peut detecter plus rapidement les cercles, et par scaling inverse, remonter à l'image orignal. Cependant on perd en précision (cercles décalées). On peut par contre se servir des détections non précises pour déterminer une zone de recherche plus limité sur la grande images :

Image -> Scale 0.5 -> Scale 0.25 -> Détection -> Remonté des résultats à Scale 0.5 -> Detection limité -> Remonté des résultats à Scale 1 -> Detection limité