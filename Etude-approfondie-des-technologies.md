# Etude approfondie des technologies

Notre sujet porte sur un site internet. Ce critère nous limite les technologies disponibles.
Nous les avons choisit, en premier lieu en fonction des possibilités de chaque technologie pour ce que nous voulons faire. Nous avons également pris en compte le fait que nous connaissons déjà quelques technologies, que certaines ont une meilleure documentation, communauté que d'autres.

* Pour le visuel, nous avons choisit d'utiliser le couple Html5/CSS3.
* Pour le traitement des informations, nous choisissons le PHP 5 côté serveur et le javascript côté client.
* Pour la base de données, nous choisissons PhpMyAdmin. C'est un SGBD fiable actuellement présent sur la majorité des serveurs web.
* Pour récupérer les données de la base, nous choisissons d'utiliser la librairie php PDO. C'est une librairie incluse dans la majorité des serveurs web. Contrairement à ces prédécesseurs qui sont de plus en plus dépréciés, elle permet une gestion d'objet en php. Elle nous propose également un système de requêtes préparées très simple d'utilisation et très rapide. Un autre atout très important est la possibilité de changer très facilement de SGBD. Au lieu d'avoir à changer de librairie, il suffit de changer une constante dans le constructeur de PDO. Cela nous permet d'éviter de perdre trop de temps si un jour, le serveur devait changer de SGBD. Il faut juste faire attention à la variante du langage SQL propre au SGBD.  
