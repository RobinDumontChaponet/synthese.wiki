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
-------------------------------------------------------------------------------------------

##Connexion :
-	Ce cas d'utilisation décrit le processus par lequel un utilisateur doit pouvoir se connecter au site
	
###Acteurs :
-	Administrateur
-	Professeur
-	Ancien

###Cas d'utilisations:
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
-	Fin si
-	Le cas d'utilisation s'arrête

-------------------------------------------------------------------------------------------

##Profil
-	Ce cas d'utilisation d'écrit le processus par lequel l'utilisateur a son profil

###Acteurs
-	Professeur
-	Ancien

###Cas d'utilisations :
-	Ajout
-	Modification
-	Suppresion
-	Ajouter Entreprise
-	Ajouter Diplome

###Scénario :
-	Le cas d'utilisation démarre sur la page Profil
-	Le site va afficher les informations relative à la personne connecté
-	L'utilisateur peut voir ses informations
-	L'utilisateur va selectionner une action
-	Tant que l'utilisateur ne se déconnecte pas
-	Si l'utilisateur clique sur son "Nom"
	-	L'utilisateur peut modifier son "Nom"
	-	L'utilisateur entre une valeur
	-	L'utilisateur clique sur "Enregistrer les modifications"
	-	Utilisation de **modification**
	-	Le site vérifie cette valeur
	-	Le site enregistre les modifications si la valeur est correcte
-	Sinon si l'utilisateur clique sur son "Adresse"
	-	L'utilisateur peut modifier son "Adresse"
	-	L'utilisateur entre une valeur
	-	L'utilisateur clique sur "Enregistrer les modifications"
	-	Utilisation de **modification**
	-	Le site vérifie cette valeur
	-	Le site enregistre les modifications si les valeurs sont correctes
-	Sinon si l'utilisateur clique sur son "Adresse mail"
	-	L'utilisateur peut modifier son "Adresse mail"
	-	L'utilisateur entre une valeur
	-	L'utilisateur clique sur "Enregistrer les modifications"
	-	Utilisation de **modification**
	-	Le site vérifie cette valeur (si c'est une adresse mail valide)
	-	Le site enregistre les modifications si la valeur est correcte
-	Sinon si l'utilisateur clique sur une information de son ou ses "Diplôme(s)"
	-	L'utilisateur peut modifier les informations de son "Diplôme"
	-	L'utilisateur entre la ou les valeur(s)
	-	L'utilisateur clique sur "Enregistrer les modifications"
	-	Utilisation de **modification**
	-	Le site vérifie cette ou ces valeur(s)
	-	Le site enregistre les modifications si les valeurs sont correctes
-	Sinon si l'utilisateur clique sur l'ajout d'un "Diplômes"
	-	Le site affiche une nouvelle ligne de Diplome
	-	Si le diplome existe déjà dans la liste
		-	L'utilisateur selectionne le diplome recherché
		-	L'utilisateur clique sur "Enregistrer les modifications"
		-	Utilisation de **ajout**
	-	Sinon
		-	L'utilisateur peut ajouter un nouveau diplome
		-	Aller vers **Ajouter Diplome**
-	Sinon si l'utilisateur clique sur la suppression d'un "Diplôme"
	-	Le site affiche une confirmation
	-	L'utilisateur confirme ou refuse
	-	Si l'utilisateur confirme la suppression
		-	Utilisation de **suppression**
-	Sinon si l'utilisateur clique sur une information de son ou ses "Entreprise(s)"
	-	L'utilisateur peut modifier les informations de son "Entreprise"
	-	L'utilisateur entre la ou les valeur(s)
	-	L'utilisateur clique sur "Enregistrer les modifications"
	-	Utilisation de **modification**
	-	Le site vérifie cette ou ces valeur(s)
	-	Le site enregistre les modifications si les valeurs sont correctes
-	Sinon si l'utilisateur clique sur l'ajout d'une "Entreprise"
	-	Le site affiche une nouvelle ligne de Entreprise
	-	Si l'entreprise existe déjà dans la liste
		-	L'utilisateur selectionne l'entreprise recherché
		-	L'utilisateur clique sur "Enregistrer les modifications"
		-	Utilisation de **ajout**
	-	Sinon
		-	L'utilisateur peut ajouter une nouvelle entreprise
		-	Aller vers la page **Ajouter Entreprise**
-	Sinon si l'utilisateur clique sur la suppression d'un "Diplôme"
	-	Le site affiche une confirmation
	-	L'utilisateur confirme ou refuse
	-	Si l'utilisateur confirme la suppression
		-	Utilisation de **suppression**

-	Fin si
-	Le cas d'utilisation s'arrête

-------------------------------------------------------------------------------------------

##Promotions

	-	L'utilisateur complète les informations relative à son Entreprise (nom, adresse, code postal, ville, cedex, pays, telephone, codeAPE)
	-	Le site vérifie cette valeur
	-	Le site enregistre les modifications si les valeurs sont correctes
	
	-	L'utilisateur complète les informations relative à son Diplome (domaine, libelle)
	-	Le site vérifie les valeur
	-	Le site enregistre les modifications si les valeurs sont correctes

-------------------------------------------------------------------------------------------

##Événements

-------------------------------------------------------------------------------------------

##Recherche

-------------------------------------------------------------------------------------------

##Messages

-------------------------------------------------------------------------------------------

##Aide

-------------------------------------------------------------------------------------------