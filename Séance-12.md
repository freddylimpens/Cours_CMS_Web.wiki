Backups de site Wordpress
==========================

Nous allons pour finir ce module de cours voir un peu plus en détail les possibilités concernant le backup de votre site Wordpress.

# Backup des fichiers et de la base

La manière la plus canonique et la plus pérenne de sauvegarder pour future restauration ou migration consiste à effectuer 2 backups:

**1 . un backup des fichiers**
- Depuis votre serveur de fichier, télécharger le dossier entier contenant votre site. 
- compressez le en .zip ou .tar.gz

**2. un backup de la base de donnée**
- depuis votre interface d'administration de la base, phpmyadmin, faite un export (SQL) de toutes les tables
- récupérez ce fichier et compressez le.

# Utilisation d'un plugin

- installez le plugin Safe Guard depuis l'admin WP > Extensions > ajouter
- faite un backup complet
- récupéree le fichier et comparez le avec les fichiers précédents. Que constatez vous ?

# MIgrer vers Wordpress.com

- OUtils > export > complet
- créer un compte
- depuis le compte WP.com, faites Import


