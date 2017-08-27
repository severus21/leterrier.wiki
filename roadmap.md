# ROADMAP

Phase 1
=======
L'objectif est de fournir les fonctionnalités minimales pour permettre l'utilisation du l'application. Pour ceci on va
* Implémenter tout la partie gestion de données (cf. *db-model.md*)
* Implémenter l'ihm et ses commandes primaires.
* Implémenter la communication entre les deux, ce qu'on veut c'est que la partie données soit complètement séparer de la partie ihm (et de la partie logique). De fait, on les interfacera à travers une API très stricte (dans la suite on utilisera deux processus séparé et une communication par socket).

## Les fonctionnalités attendues pour l'utilisateur
    Dans un premier temps il devrait pouvoir peupler (ajouter/supprimer/modifier) et afficher à son grés les listes que sont *places*, *brands*, *countries*, *shops*, *tags*, *stock_reference*. Par la suite, il faudra lui permettre de filtrer les listes et de faire des recherches.

    Dans un deuxième temps on veut pouvoir construire la hiérarchie de tags, pour ce faire il faudra permettre un affichage pratique représentant les relations d'héritage et fournir les fonctionnalités précédantes. Par ailleurs, il faudra permettre la gestion de la relation tag/produit.

    Dans un troisième temps, il faudra permettre l'ajout/suppression/modification/affichage d'exemplaires (*entries*) de façon transparente. C'est à dire que l'utilisateur n'aura pas besoin de connaitre l'architecture de la base de donnée. Par la suite, il faudra lui permettre de filtrer les listes et de faire des recherches.

Phase 2 : visualisation
=======================
On va chercher à améliorer l'expérience utilisateur en fournissant des fonctionnalités de visualisation du stock.
* On implémente les commandes étendues de l'ihm
* On ajoute une fonctionnalité :
    *-out html* permettant de spécifier le type de sortie de la requête, dans le cas d'un fichier html on outputera un code html monopage.

Phase 3 : network
=================
* On va séparer l'ihm et du reste en deux processus, la communication se fera à l'aide de socket.
* On mettra en place un mini serveur http maison (on encodera la commande dans l'url).

Phase 4 : extensions
====================
* Extraction des entrées depuis un ticket de caisse
* Un système de réservation d'exemplaires (ou mieux de quantité) pour un truc précis

