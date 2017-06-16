# Le modèle de la représentation du stock

La gestion du stock sera la pièce maitresse de l'application. Pour cela nous allons utiliser une base donnée SQL, dans soucis de protabilité nous utiliserons le SGBD *SQLite3*. De fait une base donnée sera stockée sous forme d'un simple fichier.
La localisation de la base est : *db/stock.db* et le fichier permettant de la générer est *db/stock.sql*. Son rôle est stocker les produits, leurs méta-données et leurs status. 

## De la représentation interne

De l'exemplaire au produit
==========================
Commençons par un exemple rapide pour introduire l'utilité, voir la nécessité, d'introduire une notion d'**exemplaire** plus fine que la notion naturelle de produit. Prenons dans le garde-manger :
    * un saucisson corse de 500g
    * un saucisson sec de 250g
    * un jambon cru de 5Kg
Dans cette example  il y a deux produits *saucisson* et le *jambon cru*. Le *saucisson* est présent en deux examplaires.

Plus pratiquement, les **produits** seront représentés par la table *stock_reference* et les **exemplaires** par la table *stock_entry*.

Des métadonnées
===============
Reprenons l'exemple précédant, un saucisson sec possède typiquement une marque, un pays d'origine, un poids, probablement un prix, dans certain cas une date d'expiration. Ces données seront appelées par la suite métadonnées (et définies plus formellement). Remarquons qu'elles sont liées à un **exemplaire** et non à un **produit**, ceci pour une raison très simple : les deux saucissons de notre garde-manger possèdent des masses différentes.

Ces métadonnées seront stockée directement dans la table *stock_entry*, et voici leurs définitions :
    1. la marque de l'exemplaire : 
        ici nous stockerons la liste des marques dans la table *brands* et nous associrons pour chaque exemplaire une marque de cette liste. Ceci pour éviter d'avoir à dupliquer les données entre les différents exemplaires du même marque.
        Remarquons que dans *stock.sql*, on utilise le concept de clé étrangère (foreign key). Celui ci permet d'assurer que toute marque liée à un examplaire existe dans la table *brands* ; ce qui permet d'assurer l'intégrité de la table.
        Une question se pose alors de la suppression d'une marqué liée à un produit, que faire : 
            * l'option standard sera de donner un message d'erreur avec la liste des produit liés à la marque en question.
            * l'option dite de suppression forcée sera de supprimer tous ce qui est en relation avec la marque puis de supprimer la marque
    Il faudra veiller à implementer les deux.           
    2. la quantité :
        Une quantité peut s'exprimer sous trois grandes formes différentes :
        * en terme de masse :
                [0-9]+(\.[0-9]+)?( )?[mg|g|Kg]
                ex: 
                    500 mg
                    9.1Kg
        * en terme de volume : 
            [0-9]+(\.[0-9]+)?( )?[ml|L]
            ex:
                1.1 L
                150ml
        * en nombre de pièces :
            [0-9]+( )?p
    3. le prix :
        En euros
    4. la date (absolue) de péremption :
        Qui sera stockée, du fait de la limitation d'SQlite3, sous forme de timestamp c'est à dire que la représentation de la date sera le nombre de second entre le 1er Janvier 1970 et la date concernée.
    5. le délais d'expiration :
        Qui correspond à la durée de conservation de l'exemplaire une fois déconditionné, remarquons que son unité sera la seconde.
    6. la date courante de péremption :     
        Par opposition à la date absolue de préremption qui dénote une propriété, elle dénote du status de l'exemplaire. C'est à dire, si l'objet n'a pas été déconditionné elle sera égale à la date de péremption sinon elle sera égale à la date de déconditionnement + le délais d'expiration.

        Lors de l'implémentation, il faudra faire attention à la mettre correctement à jour au fur et à mesure de la vie de l'exemplaire.
    7. le pays d'origine :
        On emploira le même procédé que pour la marque, cette fois avec la table *countries*
    8. le magazin d'achat :
        On emploira le même procédé que pour la marque, cette fois avec la table *shops*.
        Ce champs premettra notamment de comparer les prix ente les différents magazins.

Maintenant nous allons ajouter des métadonnées dites **système** au sens où elles proviennent d'actions du système :
    1. la date d'ajout dans la base :
        Même représentation que pour la date d'expiration. Cette date automatiquement ajoutée à l'insertion (cf. les fonctions sur les dates de SQLite) pourra être confondue avec la date d'achat.
    2. la date de retrait :
        Toujours le même type de représentation. Cette date sera égale à 0 quand l'exemplaire est présents moralement dans la base (ie l'objet est présent physiquement) et sinon est égale à la date de "suppression" de l'objet de la base. En pratique on ne supprime rien de la base, ce qui nous permet de conserver un historique.
        
 Enfin les métadonnées dites **utilisateurs** :
    1. la localisation de l'exemplaire :
        Typiquement dans quel placare est rangé l'objet en question. On emploira le même procédé que pour la marque, cette fois avec la table *places*.

Du système de tags
==================
Une fois le stock constitué, on veut ajouter un peu de logique au système, c'est à dire regrouper les produits en catégories virtuelles. Pour cela on va utiliser des tags (ex:*bio,comestible,feculant,etc...*) que l'on associera aux produits.
On va par ailleurs facilité l'utilsation des tags (mais pas leur pouvoir) en les structurants en hiérarchie. Ce qu'on va faire c'est définir une relation de hiérarchie entre deux tags : l'un étant l'enfant de l'autre. Et lorsque l'on ajoutera un tag à un produit, on ajoutera moralement l'ensemble de ses tags parents. 
    Cette relation est transitive, réflexive et anti-symétrique ; elle ressemble à la notion d'héritage. Il faudra donc veiller d'empecher la formation de cycles.

## Les fonctionnalités attendues pour l'utilisateur
    Dans un premier temps il devrait pouvoir peupler (ajouter/supprimer/modifier) et afficher à son grés les listes que sont *places*, *brands*, *countries*, *shops*, *tags*, *stock_reference*. Par la suite, il faudra lui permettre de filtrer les listes et de faire des recherches.

    Dans un deuxième temps on veut pouvoir construire la hiérarchie de tags, pour ce faire il faudra permettre un affichage pratique représentant les relations d'héritage et fournir les fonctionnalités précédantes. Par ailleurs, il faudra permettre la gestion de la relation tag/produit.

    Dans un troisième temps, il faudra permettre l'ajout/suppression/modification/affichage d'exemplaires (*entries*) de façon transparente. C'est à dire que l'utilisateur n'aura pas besoin de connaitre l'architecture de la base de donnée. Par la suite, il faudra lui permettre de filtrer les listes et de faire des recherches.




        

