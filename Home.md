Bienvenue dans le wiki !
##Plan

-	Introduction (Y)
-	Etude de l’existant (Y)
-	Etude approfondie des technologies à utiliser (P)
-	Etude de la base de données (J)
-	Analyse fonctionnelle
	-	Pré-réseau social (P)
	-	CSV (R)
	-	Recherche (R)
	-	Réseau social (P)
-	Etude de l'architecture de l'application
	-	Design pattern
		-	Singleton (Y)
		-	Objet métiers (Y)
		-	DAO (P)
	-	MVC (R)
	-	Définition de l'arborescence (R)
-	UML (J)
	 -  diagramme objet
	 -  diagramme de séquence
	 -  diagramme de classes
-	Etude interactions utilisateurs
    -  Description des vues (R)
    -  Sécurité (P)
-	Charte graphique (R)
-	Répartition des tâches (R)
-	Conclusion (Y)

##Compte rendu des rendez-vous professionnels

####19/12/2014	-	12h

- Recherche : Admin et Prof peuvent envoyer des mails
- Il faut un choix nul pour les menus déroulant
- Pour créer les comptes des gens, rajouter l'id au milieu des lettre prénom et nom

#####Analyse :
- Nom patronymique n'est pas modifiable, prénom non plus FAIT
- Nom d'usage peut être affiché tout le temps FAIT
- Il faut pouvoir modifier son nom marital FAIT
- Diplome ajout -> postDiplome FAIT
- Événement -> Ne peut pas être créer
- Les profs peuvent s'inscrire à un évent FAIT
- Ils peuvent créer ou modifier un évent
- Les anciens peuvent voir les inscrit à un évent FAIT
- Event -> Rajouter commentaire dans BDD FAIT
- Rechrche : Nom puis prénom FAIT
- Département : DUT Informatique FAIT
- Promos : Les licenses sont sur une année ... Mettre l'année obtention diplome quand on parle de l'année (Nous = 2015)


####05/12/2014	-	14h45

Essayer de contacter Mme Intrator afin de définir un RDV avec le professionnel

-	Analyse fonctionnelle légère

-	Gestion des droits, des événements (comment est-ce géré ? / En ce qui concerne la modification)
-	Recherche : Recherche des anciens (ajouter une prévisualisation de la recherche, analyse fonctionnelle)
-	Ajouter quelque part :
	-	Comment s'effectue la modification d'un ancien ?

-	Rapport :
	-	Page 12 : Import CSV : Régler le problème des séparateurs (nous avons défini comment cela sera gérée)
	-	Page 12 : Détailler tous les messages d'erreurs pour le CSV
	-	Page 13 : Pouvoir voir un ~~profil~~ --> Pouvoir voir un ancien
	-	Page 24 - 25 : Corriger les fautes d'orthographe ("toutjours", etc.)
	-	Ajouter des vues/exemples pour la charte graphique
	-	Programmation de l'application reflète l'analyse fonctionnelle
	
-	Gantt :
	-	A la place de "Cahier des charges" mettre "Analyse fonctionnelle"
	
####28/11/2014	-	14h30

-	Définit : 1 Moderateur général
-	Changements à faire dans rapport intermédiaire :
	-	Enlever "Rappel du" dans "Rappel du sujet"
	-	Parler de la gestions des anciens dans "Sujet"
	-	Introduction (explique ce qu'il va y avoir dans le rapport) et Conclusion
	-	Importation CSV :
		-	Il faut un minimum de donnée supplémentaire : promo, année, etc.
		-	Dire que l'on affiche la première ligne lors de l'aperçu de l'importation CSV
	-	Enlever les "..." de la page 12
	-	Développer la partie sécurité et afficher dans cette dernière la sécurité concernant le réseau social
	-	Dans la partie du réseau social :
		-	Il y a un GROUP par promo (permission remplacer en typeGroupe)
		-	COMMENTAIRE (rajouter text)
		-	Etudier ce que M. Pister a fait dans les rajouts DBB du réseau social
	-	Ajouter des numéros pour les chapitres
	-	Il y a plusieurs groupes, 1 par promotions
-	Codage :
	-	Nous utiliserons https:// au lieu de http://
	-	Pour envoyer un message à tout les anciens, prendre tout les comptes disponibles