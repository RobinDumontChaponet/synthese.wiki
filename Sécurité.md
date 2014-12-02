# Sécurité
==================

Tout le système doit être sécurisé à la fois contre les attaques extérieurs mais également par les attaques intérieurs ou mauvaises utilisations. Il faut donc tout sécuriser. 
## La sécurité par les autorisations :
La première chose à considérer est donc la question : qui a le droit d'y accéder? Toutes les personnes ayant l'autorisation d'y accéder doivent avoir un compte utilisateur sur le site. Une personne qui n'en a pas ne peux y accéder. 
La seconde : Que peut-on faire avec un compte ? A chaque compte sera associé un type de profil. Chaque type de profil aura ses autorisations. Les autorisations seront définies en fonction des pages et des actions autorisées. Par exemple les professeurs pourront voir les profils des anciens étudiants mais ne pourront pas les modifier. 
Il y a un troisième point à prendre en compte. Même si la personne a une certaine autorisation, il faut dans certains cas contrôler ce que cette personne fait. Par exemple dans le groupe de discussion de la promotion, on permet aux anciens de publier mais on va contrôler ce qu'il écrit et ne pas le laisser écrire tout et n'importe quoi afin d'éviter des problèmes. C'est pourquoi avant d'être visible, son post devra faire l'objet d'une vérification par une personne ayant un profil d'administrateur.

## La sécurité contre les attaques :
Plusieurs règles sont à établir pour éviter qu'un utilisateur interne ou externe puisse attaquer le site. 
La première règle est de toujours vérifier les informations qu'un utilisateur entre. On n'utilise pas directement ses informations pour les utiliser dans la base de données. On contrôle d'abord les informations et on utilise des requêtes préparées pour la base de données. Le but est d'éviter toutes injections de code dans le site comme les injections sql.
La seconde règle est de toujours vérifier les données que l'on passe d'une page à une autre afin d'éviter que quelqu'un ne les modifie. Par exemple si on passe un paramètre id à une page et que cet id doit être un nombre, on vérifie que le paramètre reçu soit bien un nombre et on stoppe toute la page dans le cas contraire.