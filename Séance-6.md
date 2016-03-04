Publication sur le Web et CMS
=============================
# Principe de mise en ligne sur le Web

## Principes de base

Pour héberger un site il faut avoir accès à 2 choses:
- un espace de stockage Web (Web hosting en anglais): 2 grandes familles d'hébergement sont possibles: 

    * serveur mutualisé : infra (espace disque, RAM, bande passante, BDD, etc) partagée avec d'autres clients, mais qui permet de satisfaire les besoins d'un site simple avec une fréquentation modérée.
    * serveur dédié, ou virtualisé, etc (les technos évoluent vite dans ce type d'infrastructure): infra plus performante pour des besoins spécifiques (site custom, gros traffic, etc).
    * exemple de fournisseurs : OVH, 1&1, One.com, bluehost, etc.

- un fournisseur de nom de domaine (DNS provider): vous achetez alors un nom de domaine, souvent pour 1 ou 3 ans.
  * exemple: gandi.net, mais les services de Web Hosting fournissent de plus en plus le nom de domaine également.

## Contenu statique, contenu dynamique

Par défaut, un serveur web sur lequel sont entreposés des fichiers HTML | CSS | JavaScript sera considéré comme un site "statique" car le serveur ne procédera à aucun calcul de pages au moment de la navigation. Il ne fera que "servir" le contenu au client de l'usager, contenu qui sera interprété (y compris le code JS) par le navigateur.

La mise à jour du contenu sur un tel type de site requiert donc de:
- récupérer une copie locale du fichier à modifier
- modifier les informations directement dans le code HTML, par exemple depuis un éditeur de texte installé en local, - puis de mettre à jour le fichier sur le serveur 
De plus, ce type d'architecture ne permet pas de relié de manière automatique le contenu des pages avec les données d'une base de donnée (liste de livres dans une bibliothèque par exemple, horaires de train, etc)

C'est pour permettre la mise à jour et faciliter la connexion avec des bases de données qu'on était pensé les technologies web telles que PHP, Django/Python, NodeJS, ASP.net, Java JEE, etc. Ces technologies, aliage d'un ou plusieurs languages de programmation et d'un cadre technologique (logiciels, bases de données, etc) exécutés sur des serveurs web, permettent de générer des sites web dynamiques. Ces type de sites sont  capables de mettre à jour les contenus des pages en lien avec des bases de données, et de permettre également aux internautes de modifier les données via des interfaces web plus ergonomiques.

## Exercice

Nous allons effectuer un exercice de mise en ligne et mise à jour d'un site web dit "statique"

# Les CMS

Les Content Management Systems (CMS) sont une prolongation de ces technologies orientés vers la publication de contenu, la tenu de blogs, de pages éditées collaborativement, de rédactions d'articles, etc.

Quelques références pour aider à choisir le CMS adapté à ses compétences et ses usages:

- [Comparatif de 10 CMS parmis les plus populaires](http://code.tutsplus.com/articles/top-10-most-usable-content-management-systems--net-6493)
- La page Wikipedia sur les CMS distingue les Web Content Management System (dédiés à la publication Web) des Content Management Systems, plus larges dans les applications (SI d'entreprise, gestion documentaire, etc): [Web Content Management System](https://en.wikipedia.org/wiki/Web_content_management_system)