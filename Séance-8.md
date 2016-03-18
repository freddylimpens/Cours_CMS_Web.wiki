# Prise en main d'un hébergement Web (Bdd + serveur ftp)

***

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

# Exercice

## Sur la base de donnée:

1. connectez vous à l'interface phpmyadmin avec les bons identifiants
2. repérez la(les) base(s) de données qui vous a(ont) été attribuée(s)
3. créez une nouvelle table en utilisant les données de la [table de satisfaction des gares SNCF](https://github.com/freddylimpens/IntroBD-DataJournalism/blob/master/satisfaction_gare.csv) du semestre précédant et en saisisant le code SQL correspondant (cf [les examples ci-liés](https://github.com/freddylimpens/IntroBD-DataJournalism/blob/master/course_material/SQL%20create%20examples.sql) ou les outils de conversion disponibles)
4. faites une requête permettant de lister toutes les gares parisiennes, donnez leur nombre
5. modifier une ligne de la table (nom de gare ou valeur de satisfaction)
6. exporter la base de donnée en SQL
7. effacer la

## Sur le serveur de fichier

1. connectez vous à votre espace de stockage
2. transférer votre site personnel
3. testez l'accès (en interne + en externe)
4. modifiez le contenu texte de la page principale 
5. mettez à jour le site et testez


 