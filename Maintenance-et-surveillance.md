## Cahier des charges
* Veiller à avoir des données fictives dans l’ensemble de vos tables ; pour avoir un grand
nombre d’enregistrements de « qualité » (plus de 1 000 000 de tuples pour au moins une
relation, et au moins 100 000 tuples pour toutes les autres), utiliser un site Web ou un script
de génération du genre de www.onlinedatagenerator.com ou www.generatedata.com ;
penser à vérifier la bonne hydratation de l’extension de la base de données une fois la
génération effectuée ;
* Provoquer volontairement des erreurs pour obtenir la corruption d’au moins deux tables
MyISAM de l’application ;
* vérifier toutes les tables et réparer les erreurs en utilisant les deux méthodes données en
cours : des commandes MySQL d’une part et la commande myisamchk d’autre part ;
* écrire des tâches automatisées pour l’inspection, l’optimisation et la défragmentation des
tables MyISAM de l’application ;
* mettre en place une politique de surveillance du serveur MySQL permettant de vérifier
l’ensemble des statistiques d’utilisation du serveur et faire un diagnostic à tout instant ;
* journaliser toutes les informations qui vous paraissent importantes sur le comportement du
serveur MySQL et de l’application en centralisant l’ensemble des fichiers de journalisation
de manière à ce que l’accès à ces informations puisse être immédiat et constant.


## Travail effectué
### #️⃣ Générateur de tuples
Le générateur de tuples que nous avons créé génère 500 000 tuples pour la table blessure_chevaux et peut être lancer autant de fois qu'on le souhaite (vous pourrez le retrouver dans pubic/datagenerator.php).
Les autres tables (de 100 000 tuples) ont été rempli grâce à un générateur en ligne (onlinedatagenerator.com).

### #️⃣ Maintenance Surveillance
Nous avons créé :
* Un fichier de journalisation
* Un fichier de politique de surveillance
* 2 fichiers d'inspection, d'optimisation et de défragmentation des tables myisam en MySQL et en myisam.
Tous ces fichiers sont disponibles à la racine du projet
