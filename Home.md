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

####31/03/2015 - 10h30


####26/03/2015 - Une certaine autre heure

- Problème messagerie
- Spé ne marche pas
- Etablissement post DUT SELECT (faire un SELECT)
- Ajouter un select pour travail - FAIT
----------------------------------
DD/MM/AAAA est le format de date française
----------------------------------
- Entreprise modifier bug par exemple chez Frederic Alami (probablement dû à la date dans le param)
- Profil -> Rajouter les _POST lorsque l'on envoie le FORM
- Etablissement -> préciser les champs erreur et mettre par défaut France comme pays
- Header page précédente
- Sur Firefox : Tout brûle (en particulier les dates car les input ne sont pas en date)

####19/03/2015 - Une certaine heure

- Importation CSV - URGENT ET IMPORTANT - PRIORITEE
- Ne pas oublier : 20 Juin 2015 -> les 30 ans de l'IUT, faire une petite présentation


####16/03/2015	-	9h
- entreprise-select -> laisser les infos et date erreurs FAIT (il reste à voir si il existe déjà sur les dates)
- Ne pas autoriser le travail à deux endroits
- Idem pour les diplômes
- DiplomeDUT -> Incohérence des données
- Promotions par liste
- Import -> regarder les potentiels incompatibilités pour CSV (il n'y a pas de message d'erreur)
- Ajout ancien dans un event par un admin
- Gestion parents ...
- Partie aide pour les utilisateurs
- Recherche - > Un select ALL et select sur multiples pages (faire un tableau qui contient les ID ?)
- Departements IUT -> Faire la page ! (En cours)
- Entreprise-modifer à faire
- entreprise -> on peut mettre une date inférieure

Redonner une liste des choses non faites ou en cours pour le mercredi 18/03/2015

####27/02/2015	-	12h
- Finir l'importation CSV avec toutes les données
- Mettre une image qui n'est pas une image -> ça plante (profils) EN COURS - Robin
- Tester sur FRANCE et Lux le code postal -> si il est renseigné on fait un test, sinon rien
- Mettre le pays de base sur FRANCE
- Laisser les infos quand il y a une erreur EN COURS - Victor ('.(($_POST['country'] == $pays)?'selected':'').' pour les options)
- Mettre des options blanches et pas sélectionner quelque chose de base
- On revient pas sur les bonnes pages avec les retours (ex quand on crée une entreprise depuis entreprise select, on revient sur entreprises et pas entreprise-selectionner)
- Les dates ne sont pas toutes testés ? EN COURS - Victor
- Création de comptes : NDC à mettre en miniscule et enlever les accents
- Promotions : Mettre le NOM avant et en maj
- Promotions : Dans l'affichage de grosses liste, mettre les infos de la recherche (Diplomes, Travail, spé, etc.)
- Eventuellement (mais bon faudrait) rajouter un bool dans ancien et faire en sorte de ne pas afficher ses infos aux personnes autre que l'admin
- L'admin est absolu

####09/01/2015	-	10h
- **IMPERATIF : FAIRE LE CSV ET RECHERCHE**
- Un prof et un admin peuvent ajouter des personnes dans un évent
- Il faudrait mieux voir Inscrits/Passés/Autres dans Evenements
- Il faut renommer Autres en Non inscrit (FAIT)
- Recherche : La plage de date : On peut faire 2015-2014 or c'est impossible
- Spécialisation : C'est un SELECT qu'il faut faire, afin de selectionner une des spécialités dans la DB
- CSS : Recherche pas si grande (taille)
- Diplôme (l'histoire des sigles)
- Profil : Diplômes, faire deux sections, une pour le diplôme et une pour le diplôme post (fait)
- Diplôme : Editer le diplôme lui même (note + date)
- Entreprise : Faire l'ajout
- General : Changer les dates en format français (Probablement ex : 4 Janvier 2014)
- Diplôme : Faire un test sur le résultat si > 0 idem pour les dates
- Entreprise : Test date, enlever les débugs
- General : Mettre des retours sur les pages, afin d'aller sur celle précédente
- Profil : Regrouper par ligne les différents diplôme etc., ils sont trop gros OK pour la vue général mais pas l'edit
- Profil : Ajouter un diplôme doit être directement dans le profil, il reste également dans "Editer"
- Groupe : Afficher le nom du groupe sur la page du groupe
- General : Ajouter une liste des utilisateurs pour l'admin (en cours)
- General : L'admin peut modifier le mot de passe des gens (en cours)
- Profil : Le bouton éditer ne s'affiche parfois pas même si c'est la personne connecté (faire Promos -> Choisir son propre nom avec l'utilisateur connecté, observer le manque de "Editer")
- Promotions : Afficher le nombre de personnes dans une promotion OK
- Profil : Ajouter les spécialisation d'une personne
- Robin : créer groupe ne taigger pas le menu (What ?)
- Admin + Prof + Personne connecté voit les parents de la personne + modif des parents OK
- Profil : Mettre une liste des pays au lieu d'un text OK
- Profil et General : Message d'erreur en rouge
- Entreprise : Ajouter le code APE de l'entreprise OK
-            : Modifier les ents et le code ape OK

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