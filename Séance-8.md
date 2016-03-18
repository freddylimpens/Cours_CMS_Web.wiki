Prise en main d'un hébergement Web (Bdd + serveur ftp)
======================================================

Cette séance sera consacrée à la prise en main d'un serveur FTP, utilisé pour le transfert de fichier vers le serveur Web hébergeant votre site, et la base de donnée qui y est attachée.

# Paramètres les plus courant des accès serveur + BDD

Les accès qui vous sont fournis par l'Université sont semblables à ceux qui vous seraient donné par un fournisseur Web, à savoir une base de données (BDD) et accès pour le dépôt de fichier sur un serveur FTP (File Transfert Protocol).

Décodons ensemble les informations couramment délivrées.
 
## Base de données

Les bases de données sont hébergées sur des serveurs spécifiques, qui ont donc leur propre adresse

- Identifiant: `unidentifiantunique` classique
- Mot de passe : `mdp909tres4securisE`
- Base de donnees : `nomdebasededonnes` un identifiant pour le nom sur le serveur de BDD
- Serveur base de donnees : `adresse.serveurbdd.example.fr` une adresse de serveur (sans `http://`)
- Adresse de phpmyadmin : `https://phpmyadmin.example.fr` l'adresse vers l'interface qui permet d'administrer la base. 

## Depot de fichiers 
Il s'agit le plus souvent d'un serveur FTP qui permet de déposer des fichiers via un *client FTP* (FileZila sur Linux, DuckDuckGo sur Mac, etc).

- Identifiant : `unidentifiant`
- Mot de passe : `mdpsafe`
- Adresse du serveur: `sftp://sftp.example.fr` ou peut être donné sour la forme  `sftp.example.fr`avec le protocole (ici `sftp`) à préciser.
- Port: un numéro (souvent 22, ou 222) à spécifier.

## URL de l'accès Web

Bien souvent l'hébergeur vous propose de voir votre site à une URL précise, indépendemment du nom de domain que vous aurez pu prendre par ailleurs. Il s'agit bien souvent d'une adresse donnée par l'architecture du système d'hébergement.

Par exemple:

- URL de l'espace d'hebergement: https://hebergement-peda.univ-lille3.fr/~flimpens

**NB. pour accèder à la documentation spécifique à l'hébergement Lille 3 :**
Documentation: https://ged.univ-lille3.fr/nuxeo/nxfile/default/8a8d0ebb-6384-4bfd-8ef7-8df4e3461299/blobholder:0/ProcedureHebergement.pdf 


 