#ROADMAP

Phase 1
=======
L'objectif est de fournir les  fonctionnalités minimales pour permettre l'utilisation du l'application. Pour ceci on va
* Implémenter tout la partie gestion de données (cf. *db-model.md*)
* Implémenter l'ihm et ses commandes primaires.
* Implémenter la communication entre les deux, ce qu'on veut c'est que la partie données soit complétement séparer de la partie ihm. De fait, on les interfacera à travers une API très strict (dans la suite on utilisera deux processus séparé et une communication par socket).

Phase 2 : visualisation
=======================
On va chercher à améliorer l'experience utilisateur en fournissant des fonctionnalités de visualisation du stock.
* On implémente les commandes étendues de l'ihm
* On ajoute une fonctionnalité :
    *-out html* permettant de spécifier le type de sortie de la requête, dans le cas 
d'un fichier html on outputera un code html monopage.

Phase 3 : network
=================
* On va séparer l'ihm et du reste en deux processus, la communication se fera à l'aide de socket.
* On mettra en place un mini-serveur http maison (url sera la commande)

Phase 4 : extensions
====================
* Extraction des entrées depuis un ticket de caisse
* Un système de réservation d'exemplaires (ou mieux de quantité) pour un truc précis

