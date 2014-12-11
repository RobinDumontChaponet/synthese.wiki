# Analyse Fonctionnelle

Dans ce projet, 3 acteurs (ou type d'utilisateur) différents sont présent : Administrateur, Professeur et Ancien (le mot "utilisateur" sera écrit pour désigner la totalité des personnes utilisant ce programme)

Précondition : Etre connecté au site avec un compte
-	Acteur : Administrateur
	-	Description : L'administrateur doit pouvoir ajouter un événement
	-	Scénario : 
		-	Le scénario commence sur l'écran "Événements"
		-	L'administrateur clique sur "Ajouter un événement"
		-	L'administrateur remplit un formulaire d'ajout d'événement avec les informations : Type d'événement, date
	
	-	Description : L'administrateur doit pouvoir modifier un événement
	-	Scénario :
		-	Le scénario commence sur l'écran "Événements"
		-	L'administrateur clique sur un événement
		
		
/* TEST 2 */

##Connexion :
-	Ce cas d'utilisation décrit le processus par lequel un utilisateur doit pouvoir se connecter au site
	
###Acteurs :
-	Administrateur
-	Professeur
-	Ancien

###Cas d'utilisation utilisés:
-	Profil
-	Promos
-	Recherche
-	Événements
-	Messages

###Scénario
-	Le cas d'utilisation démarre lorsque l'utilisateur ouvre la page internet du site
-	Le site va afficher la page d'identification
-	L'utilisateur va remplir nom de compte et mot de passe
-	Le site va vérifier les informations
-	Le site va donner l'accès et démarrer la session de l'utilisateur
-	Le site va renvoyer l'utilisateur sur la page d'accueil du site
-	L'utilisateur va selectionner une action
-	Tant que l'utilisateur ne se déconnecte pas
-	Si l'utilisateur selectionne Profil - Précondition : Acteur = Ancien ou Professeur
	-	Aller sur la page Profil
-	Sinon si l'utilisateur selectionne Promotions
	-	Aller sur la page Promotions
-	Sinon si l'utilisateur selectionne Recherche
	-	Aller sur la page Recherche
-	Sinon si l'utilisateur selectionne Événements
	-	Aller sur la page Événements
-	Sinon si l'utilisateur selectionne Messages
	-	Aller sur la page Messages
-	Sinon si l'utilisateur selectionne Aide
	-	Aller sur la page Aide
-	Sinon si l'utilisateur selectionne Deconnexion
	-	Le site déconnecte l'utilisateur et ferme sa session
	-	Le site renvoie l'utilisateur sur la page de connexion
	-	Aller sur la page Connexion
-	Le cas d'utilisation s'arrête

##Profil
##Promotions
##Événements
##Recherche
##Messages
##Aide