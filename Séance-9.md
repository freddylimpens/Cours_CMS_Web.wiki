Installation d'un CMS (Wordpress)
========================

# Comparatif des CMS

Les Content Management Systems (CMS) sont une prolongation de ces technologies orientés vers la publication de contenu, la tenu de blogs, de pages éditées collaborativement, de rédactions d'articles, etc.

Quelques références pour aider à choisir le CMS adapté à ses compétences et ses usages:

- [Comparatif de 10 CMS parmis les plus populaires](http://code.tutsplus.com/articles/top-10-most-usable-content-management-systems--net-6493)
- La page Wikipedia sur les CMS distingue les Web Content Management System (dédiés à la publication Web) des Content Management Systems, plus larges dans les applications (SI d'entreprise, gestion documentaire, etc): [Web Content Management System](https://en.wikipedia.org/wiki/Web_content_management_system)

# Installation de Wordpress

Nous allons aujourd'hui procéder à l'installation d'un CMS maintenant que vous maitrisez les bases de l'utilisation d'un serveur FTP et d'un serveur de base de données. [Wordpress](https://wordpress.org) est l'un des CMS Web les plus répandus à l'heure où ces lignes sont écrites. Nous allons utiliser cet outils pour l'exercice mais gardez en tête que d'autres CMS peuvent être mieux adapté à votre usage. Une bonne part de ce que nous allons voir est générique concernant l'installation de plateforme dynamiques écrites en PHP et dépendant d'une base de données MySQL.

## Choix de version et récupération des fichiers

- s'assurer que les prérequis sont disponibles dans notre offre d'hébergement: vérifier à partir de la page ["requirements"](https://wordpress.org/about/requirements/) que l'offre disponible ([lien vers la doc](https://ged.univ-lille3.fr/nuxeo/nxfile/default/8a8d0ebb-6384-4bfd-8ef7-8df4e3461299/blobholder:0/ProcedureHebergement.pdf)) propose les éléments suivants:
    - version de PHP 
    - version de MySQL
- récupérer le fichier https://wordpress.org/download/

## Réglage de la base de données

Les droits dont vous disposez avec les bases de données fournies par l'Université sont restreints. Vous ne pouvez donc pas créer vous même de nouvelle base de données ou de nouveau utilisateur.

Lors de l'installation vous aurez simplement à indiquer le nom de base et le nom d'utilisateur associé.

## Configuration des fichiers sources
 
Dans le cas de Wordpress, vous avez la possibilité de configurer les accès à la base de donnée en éditant le fichier `wp-config.php`. Suivez les instructions à la page https://codex.wordpress.org/Editing_wp-config.php.


## dépôt sur le serveur FTP

- décompressez l'archive téléchargé, 
- avec le client FileZilla, déposez le contenu du dossier décompréssé ou bien à la racine du serveur ftp pour un accès direct, ex `http://monsite.fr`, ou bien dans un dossier que vous aurez au préalable créé, e.g `wp` et dans ce cas le site sera accessible à l'adresse `http://monsite.fr/wp/`


## Installation sur le serveur

L'installation se fait simplement en visitant depuis votre navigateur la page principale soit `http://monsite.fr` ou `http://monsite.fr/wp/` selon votre choix à l'étape précédente. 

Lors de cette étape le logiciel d'installation initie la base de donnée; retournez à la page d'administration de votre base de données et observez les nouvelles tables créées. 

L'installeur vous demande également de rentrez certaines informations de base ainsi qu'un login et mot de passe pour l'administrateur; choisissez les soigneusement et ne reprenez pas les autres mots de passe fournis (serveur FTP ou base de données). 

Dans certains cas rarissimes, certaines erreurs peuvent être corrigées en modifiant les données directement dans la base, mais faites attention, cela peut avoir de facheuse conséquences! Pensez à **toujours effectuer une sauvegarde de la base de données** avant toute intervention. 

Une fois installé, votre site réside (physiquement) en grosse partie dans la base de donnée; si vous souhaitez migrer votre site vers un autre hébergeur il vous faudra donc faire un export de cette base et un ré-import dans la base de données du nouvel hébergeur. Cette opération sans grande difficulté doit cependant être effectuée avec précautions en suivant par exemple [ces instructions](https://codex.wordpress.org/Moving_WordPress).

## Administration 

Une fois l'installation terminée, vous pouvez accéder à l'interface d'administration de votre nouveau site à l'adresse `http://monsite.fr/wp/wp-admin` ou `http://monsite.fr/wp-admin`.
