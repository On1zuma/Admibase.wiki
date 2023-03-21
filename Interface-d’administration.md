
![admibase list data](https://user-images.githubusercontent.com/23278834/226668973-264bca92-4bf5-4b18-b1c7-e4d4c0ccb705.png)



## Objectif
Créer une interface d’administration permettant d’administrer une partie ou intégralité d’un système d’informations, notamment par des intervenants ne
maitrisant pas le projet ou n’ayant pas de formation technique. Ainsi, l’application doit être graphique, épurée, robuste et simple d’utilisation.

## Cahier des charges
*  La liste des objets doit être paginée.
*  La liste est ordonnable grâce aux en-têtes du tableau.
*  La liste peut être filtrée par le biais d’un formulaire de recherche.
*  Les objets peuvent être créés, édités ou supprimés.
*  Les objets sélectionnés peuvent être supprimés par lot.
*  La validation des formulaires est active.
*  Utilisation de messages pour donner des retours à l’utilisateur.

## Info technique
* Machine virtuel : **LAMP**
* Base de donnée : **MySQL**
* Langages utilisés : **HTML**, **CSS**, **PHP**, **Javascript**, **SQL**
* Design de l'interface : **Bootstrap**


## Travail effectué

### #️⃣ Login/Logout
En remplissant le formulaire ci-dessous une requête à la base MySQL est effectué pour vérifier si l'utilisateur entré existe, et, en cas de succès, l'ID de l'utilisateur est enregistré en SESSION et nous sommes redirigé vers la pages de visualisation des tables dont cet utilisateur à le droit d'accéder.
En cas de clique sur **logout** l'utilisateur est déconnecté et redirigé vers la page de login et la variable de SESSION est détruite.

![admibaselogin$](https://user-images.githubusercontent.com/23278834/226662113-0d8a50ff-e3eb-463e-a859-73dfea8f6377.png)



### #️⃣ Pagination
Pour la pagination nous avons ajouté des boutons qui change l'url de la page avec un GET qui met **page** en paramètre.
1. Un bouton **Previous** pour aller vers la page précédente
2. Un boutons pour aller vers **2 pages en arriere**
3. Un bouton pour aller vers **1 page en arriere**
4. Un bouton qui indique **sur quelle page nous sommes**
5. Un bouton pour aller vers **1 page en avant**
6. Un bouton pour aller vers **2 page en avant**
7. Un bouton **Next** pour aller vers **la page suivante**

![pagination](https://user-images.githubusercontent.com/23278834/226634405-ba05318e-0f80-4a7b-897a-f5c1a3ab95cc.png)
![paginationurl](https://user-images.githubusercontent.com/23278834/226634221-c8a1aa94-26eb-47e6-912a-aa52b3864f08.png)



### #️⃣ Filtre par en-tête
Quand on clique sur une en-tête l'url de la page sera changé par :
`list-data.php?table=tablecourante&column=colonnecliqué&order=ASC`

> ASC = Ascendant

> DESC= Descendant

_Exemple ordre croissant par item_id :_

![filtre croissant](https://user-images.githubusercontent.com/23278834/226638554-ed278b81-aee1-41e9-881c-000639d60bcf.png)

_Exemple ordre décroissant par date (début) :_

![filtre decroissant](https://user-images.githubusercontent.com/23278834/226639051-afecb3a5-0801-4157-989e-1fdaabe34d38.png)



### #️⃣ Filtre par recherche
La recherche se fait dans un input sur tous les champs et sur toutes les lignes de la table (même celles situées dans d'autres pages).

_Exemple recherche :_

![recherche](https://user-images.githubusercontent.com/23278834/226651053-37428f54-cbcc-4ce3-a1a5-b7904a495401.png)



### #️⃣ Création Edition Suppression d'objet
_Boutons création, suppression et édition :_

![creer editer supprimer](https://user-images.githubusercontent.com/23278834/226653243-422fb68a-2f66-4a9f-aef4-9d94139aeff5.png)

Pour créer un objet on clique sur **Create** puis on rempli le formulaire

![formcreation](https://user-images.githubusercontent.com/23278834/226656145-7b737f91-8530-4971-b603-c2698b771c4f.png)


Pour éditer un objet on clique sur **Edit** puis on modifie le formulaire

![image](https://user-images.githubusercontent.com/23278834/226655616-274c6b4b-062e-4f5e-89ea-132681ac3279.png)


Pour supprimer des objets il faut d'abord les sélectionner puis cliquer sur **Delete** (on peut donc en supprimer plusieurs d'un coup):

![selectionne](https://user-images.githubusercontent.com/23278834/226654471-b929ed67-98b9-4113-84f6-950ed2650504.png)



### #️⃣ Message de retour utilisateur
Quand on clique sur **Delete** sans avoir sélectionné un objet, un message **alert** apparait.

![messagedelete](https://user-images.githubusercontent.com/23278834/226657398-19d527b2-cf58-411e-8551-828e6fa21d93.png)


### #️⃣ Sécurité
Si un utilisateur (malin) tente de modifier l'url du site pour accéder à une table dont il n'a pas accès, une vérification de droit sera effectué et l'utilisateur sera automatiquement redirigé vers la page de visualisation des tables.
