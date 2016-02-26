Création d'une carte de visite en ligne
=======================================

Sur la base des fichiers [one_page_image_bg.html](https://github.com/freddylimpens/Cours_CMS_Web/blob/master/one_page_image_bg.html) et [one_page_image_bg.css](https://github.com/freddylimpens/Cours_CMS_Web/blob/master/one_page_image_bg.css) qui utilisent l'image [media/chemin_brumeux.JPG](https://github.com/freddylimpens/Cours_CMS_Web/blob/master/media/chemin_brumeux.JPG), réalisez votre propre "business card" en ligne. 

Le petit paragraphe de texte vous présentera succintement, et vous ajouterez une photo (ou image) sur le côté de ce texte (réutilisation de l'affichage double colonne vu précedemment).

Le principe de ce code HTML repose sur les différentes propriétés codées par la règle "position" de CSS, en particulier cet exemple couvre les interactions et les comportements générés par les propriétées:

- `position: fixed` : qui permet de placer de manière fixe (sans déplacement avec le scroll) par rapport au "viewport", i.e la fenêtre du navigateur; ici c'est la `<div id="bg">` qui est placée de cette manière afin de fonctionner comme un "canevas" sur lequel se positionnera l'image
- `position: absolute`: qui permet de placer un élément par rapport à la position de l'élément conteneur, ici l'image par rapport à la `<div id="bg">`. Notez aussi l'usage de `margin:auto` pour centre l'image.
- `position: relative`:  qui permet de placer un élément relativement par rapport à sa position normale; ici c'est le bloc `wrap_page` qui contient le texte qui naturellement se placera dans le coin en haut à gauche, et qui est légèrement recentré à l'aide des propriétés `margin` . NOtez aussi le positionnement en "altitude" avec `z-index` qui nécessite un élément "positionné" pour être effectif.

**Références:**

- http://www.w3schools.com/css/css_positioning.asp
- http://www.w3schools.com/css/css_margin.asp
- http://www.w3schools.com/cssref/pr_pos_z-index.asp
