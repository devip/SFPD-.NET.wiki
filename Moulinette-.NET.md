## Moulinette .NET

Il y a des informations dans le OneNote du boulot. 

Hashtag **#moulinette**

***
Seb me propose d'aller rechercher les données dans sa DB. Voir conversation skype!!!

Source : C:\Development\DotNetCore\sfpd.workflows\SFPD.Workflows\Jobs\UpdateOracleTasks.cs

	- La lecture des information est propagée à mon job.
	- La validation des données en entrée est terminé.
	- Les 2 tables sont lues dans des listes EF.

A faire :
	- Créer une instance de OraclePersonne 
	-  Check exists in db (Vérifier dans les listes EF)
	-  If exists, lead to Upd
	-  If not exists lead to insert.
	- Refaire les stats de fin cfr moulinette : Nbr insert, Nbr update, Nbr error aux ops db…

Remarque :
	- Arno envoie nl/fr . Il faut convertir en F ou N


Si on va rechercher les données dans la DB sql server.

A faire :
	- Garder une trace du développement basé sur le fichier. On ne sait jamais.
	- Le rapport de move doit être fait ) post iori
		○ Qd même lire le fichier pour la séquence
		○ Lire dans la wfDb un individu
			§ Signifier l'absence dans la db au cas où.
		○ Tenter de trouver l'individu dans Oracle
			§ Existe 
				□ Comparer les informations pour le mouvement (rapport moves)
				□ Comparer les informations pour le départ (rapport moves)
				□ Appliquer les modifications si nécessaire
			§ N'existe pas
				□ Nouveau user dans le rapport move
				□ Ajouter dans oracle
	- REMARQUE : Je garde la validation poureffet utile
	
		
				

> Seb me propose d'aller rechercher les données dans sa DB. Voir conversation skype!!!

Source : C:\Development\DotNetCore\sfpd.workflows\SFPD.Workflows\Jobs\UpdateOracleTasks.cs

	- La lecture des information est propagée à mon job.
	- La validation des données en entrée est terminé.
	- Les 2 tables sont lues dans des listes EF.

A faire :
	- Créer une instance de OraclePersonne 
	-  Check exists in db (Vérifier dans les listes EF)
	-  If exists, lead to Upd
	-  If not exists lead to insert.
	- Refaire les stats de fin cfr moulinette : Nbr insert, Nbr update, Nbr error aux ops db…

Remarque :
	- Arno envoie nl/fr . Il faut convertir en F ou N


Si on va rechercher les données dans la DB sql server.

A faire :
	- Garder une trace du développement basé sur le fichier. On ne sait jamais.
	- Le rapport de move doit être fait ) post iori
		○ Qd même lire le fichier pour la séquence
		○ Lire dans la wfDb un individu
			§ Signifier l'absence dans la db au cas où.
		○ Tenter de trouver l'individu dans Oracle
			§ Existe 
				□ Comparer les informations pour le mouvement (rapport moves)
				□ Comparer les informations pour le départ (rapport moves)
				□ Appliquer les modifications si nécessaire
			§ N'existe pas
				□ Nouveau user dans le rapport move
				□ Ajouter dans oracle
	- REMARQUE : Je garde la validation poureffet utile
	
		
				

