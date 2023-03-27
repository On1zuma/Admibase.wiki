## Cahier des charges
* Tester quatre moyens de sauvegarde différents ainsi que leur moyen de restauration
associé ;
* Mettre en place des tâches automatisées, en choisissant un ou plusieurs moyens de
sauvegarde différent, pour faire des backups fréquents, fiables et peu intrusifs des
données de votre base de données ;
* Utiliser votre machine virtuelle Node1 pour mettre en place un système de réplication
MySQL comportant un esclave unique ; puis constater le bon fonctionnement du système ;
* Simuler volontairement une panne du serveur maître pour avoir une désynchronisation du
système de réplication ;
* Remplacer le serveur maître sans interruption en conservant le serveur esclave
d’origine ;
* Mettre en place une politique de sécurité du serveur MySQL ; l’ensemble des règles de
sécurité générales ainsi que les modifications du fichier d’options du serveur MySQL
doivent être prises en compte.