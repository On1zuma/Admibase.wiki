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

## Travail effectué

### #️⃣ Sauvegardes et restauration associées
* a. Sauvegarde logique avec mysqldump:
Sauvegarde: `mysqldump -u utilisateur -p mot_de_passe --all-databases > backup.sql`
Restauration: `mysql -u utilisateur -p mot_de_passe < backup.sql`

* b. Sauvegarde physique avec mysqlpump:
Sauvegarde: `mysqlpump -u utilisateur -p mot_de_passe --all-databases > backup.sql`
Restauration: `mysql -u utilisateur -p mot_de_passe < backup.sql`

* c. Sauvegarde avec XtraBackup (outil de Percona):
Sauvegarde: `xtrabackup --backup --target-dir=/chemin/vers/backup --user=utilisateur --password=mot_de_passe`
Restauration: `xtrabackup --prepare --target-dir=/chemin/vers/backup && xtrabackup --move-back --target-dir=/chemin/vers/backup`

* d. Sauvegarde avec MySQL Enterprise Backup (solution payante):
Sauvegarde: `mysqlbackup --user=utilisateur --password=mot_de_passe backup`
Restauration: `mysqlbackup --user=utilisateur --password=mot_de_passe copy-back-and-apply-log`

### #️⃣ Mettre en place des tâches automatisées
Utilisez cron pour Linux ou Task Scheduler pour Windows. Voici un exemple avec cron:
* a. Ouvrez le fichier crontab: `crontab -e`
* b. Ajoutez une ligne pour effectuer une sauvegarde quotidienne à minuit avec mysqldump: `0 0 * * * mysqldump -u utilisateur -p mot_de_passe --all-databases > /chemin/vers/backup/backup-$(date +\%Y\%m\%d).sql`

### #️⃣ Mise en place d'un système de réplication MySQL avec un esclave unique
* a. Configurez le serveur maître en modifiant le fichier my.cnf: server-id = 1 log-bin = mysql-bin binlog-do-db = nom_de_la_base_de_donnees
* b. Redémarrez MySQL
* c. Créez un utilisateur pour la réplication sur le serveur maître
* d. Prenez note des informations de réplication (`SHOW MASTER STATUS`)
* e. Configurez le serveur esclave en modifiant le fichier my.cnf:
server-id = 2
replicate-do-db = nom_de_la_base_de_donnees
* f. Redémarrez MySQL
* g. Configurez le serveur esclave avec les informations de réplication (`CHANGE MASTER TO ...`)

### #️⃣ Simuler une panne du serveur maître
Arrêtez le serveur MySQL sur le serveur maître: `sudo systemctl stop mysql`

### #️⃣ Remplacer le serveur maître sans interruption en conservant le serveur esclave d'origine:
* a. Configurez un nouveau serveur maître en suivant les étapes 3a et 3b
* b. Effectuez une sauvegarde du serveur maître actuel
* c. Transférez cette sauvegarde vers le nouveau serveur maître et restaurez-la
* d. Configurez la réplication entre le nouveau
