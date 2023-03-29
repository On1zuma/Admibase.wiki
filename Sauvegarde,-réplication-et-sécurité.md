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

### #️⃣ Sauvegarde 
`mysqldump --opt gamedb > backup-gamedb.sql`

Lancer le fichier une fois : `php sauvegarde_dump.php`

Pour une sauvegarde avec mysql php voir : [Maintenance/sauvegarde_mysql.php](https://github.com/On1zuma/Admibase_SIBD/blob/main/Maintenance/sauvegarde_mysql.php)

### #️⃣ Restauration
`mysql -u tache_automatisee -ptacheAutosecurite -e "source /patch/backup-file.sql" game_db`

`crontab -e`

`30 3 * * * /usr/bin/php /var/www/Admibase_SIBD/Maintenance/restaure_dump.sh || logger -t restaure_dump` "La tâche cron a échoué"

Pour une restauration avec mysql php voir : [Maintenance/restaure_mysql.php](https://github.com/On1zuma/Admibase_SIBD/blob/main/Maintenance/restaure_mysql.php)

### #️⃣ Réparer
Inspecter
`myisamchk -d -c -i -s`

Réparer :
`myisamchk -a -r –e`

Optimiser, analyser :

`myisamchk -a -d`

`crontab -e`

`0 3 * * * /var/www/Admibase_SIBD/Maintenance/repair_myisamchk.sh|| logger -t repair_myisamchk "La tâche cron a échoué"`

Pour une réparation moyenne (plutôt rapide) avec mysql voir : [Maintenance/repair_mysql__medium.php](https://github.com/On1zuma/Admibase_SIBD/blob/main/Maintenance/repair_mysql__medium.php)

Pour une grosse réparation (plutôt longue) avec mysql voir : [Maintenance/repair_mysql_extended.php](https://github.com/On1zuma/Admibase_SIBD/blob/main/Maintenance/repair_mysql_extended.php)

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

### #️⃣ Politique de sécurité

Écrire tables et fichiers de journalisation sur disque :
`mysqladmin -u tache_automatisee -p tacheAutosecurite refresh`

Surveillance des threads :
`mysqladmin -u tache_automatisee -p tacheAutosecurite processlist`

Surveillance des variables :

`mysqladmin -u tache_automatisee -p tacheAutosecurite variables`

`crontab -e`

`0 1 * * * /var/www/Admibase_SIBD/Maintenance/politique_surveillance.sh|| logger -t politique_surveillance "La tâche cron a échoué"`
