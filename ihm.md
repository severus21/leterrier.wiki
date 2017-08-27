# Interface Homme Machine

On se dotera de type d'interface une **cli** (*command line interface*) par requêtes :
on tapera une commande et l'interface affichera la réponse puis finira.
On définira de fait un système de commande à l'aide des arguments d'exécution de l'ihm, ex :
```
./ihm action --name_param1 param1 --name_param2 param2 etc...
```

Chaque action aura des paramètres propres cependant on s'attachera à utiliser les même notations pour des usages similaires.

Les commandes primaires
=======================
1. *add\_brand* : 
    Input : ```add_brand "brand\_name"```
    Output : 
    1. ```brand_name has been added to brands!```
    2. ```display the internal error```
2. *list\_brands* :
    Input : ```list_brands```
    Output :
    1. ```
        ------------
        |id | name |
        ------------
        |1  | name1|
        |2  | name2|
            ....
        ------------
        Brands : number_of_brands
    ```
    2. ```display the internal error```

2. *remove\_brand* :
    Input : ```remove_brand "name of the brand"``` 
    Notons que pour la suppression il y a une option ```-f```(cf.db-model.md)
    Output :
    1. ```brand name as been removed!```
    2. ```display the internal error```
3. *update\_brand* :
    Input : ```update_brand "name of the brand" "new name"``` 
    Output :
    1. ```brand past name as been updated into new name !```
    2. ```display the error```
4. On met en place les mêmes actions pour *places*, *countries*, *shops*, *tags*, *stock_reference*.
 
6. On met en place les mêmes pour *ref_r_tag*, *tags_relation* 
7. *add\_entry* :
    Input : ```add_entry name --ref id/name --brand id/name brand --amount xx --price xx --expiration_date --expiration_date xx --origin id/name --shop id/name --place id/name```
    Notons donc qu'il faudra automatiquement générer les champs restants, tous les arguments sont obligatoires. Enfin, dans le cas d'un id/name il faudra dans le cas d'un nom de faire une recherche pour trouver dans la base l'id correspondant ou failed.
    Output :
    1. ```Stock entry stock_id has been successfully inserted :
            - name              = xxx
            - brand             = name(id)
            - price             = xxx
            - expiration_date   = xxx (à un format dd-mm-aaaa a priori)
            - expiration_delay  = xxxx (même format)
            - orgin             = name(id)
            - shop              = name(id)
            - place             = name(id)

            and it is linked to ref_name(ref)
        ```
    2. ```Missing attibuts : name_of_attributs```
    3. ```Bad attributs **name_attribut** : reason```
    Notons que la raison pour brand/origin/shop/place/ref sera principalement que la valeur n'est pas présente dans la table.
    Pour les autres sera probablement des valeurs/formats éronnés.

    4. ```display the internal error```
8. *remove\_entry* :
    même chose que *remove\_brand*

9. *update\_entry* : 
    Input : ```update_entry id/name --ref id/name --brand id/name brand --amount xx --price xx --expiration_date --expiration_date xx --origin id/name --shop id/name --place id/name```
    tous les paramètres sont optionnels (sauf entry id/name) mais il en faut au moins un.
    Output :
    Comme pour *add\_entry*
10. *list_entries* :
    Input : ```list_entries```
    Output : cf.$list\_brands* étendue aux attributs de la table *stock\_entry*
    
    
 Les commandes de visualisations :
 =================================
 1. La liste étendue des references :
    Input : ```list\_references -e```
    Output : ```
        Reference : Name 1
        Tags : liste de tous les tags en relation avec la ref(ie il faut reconstruire localement la hiérarchie de tags)
            1. Entry 1 name, inline description
            2. Entry 2 name, inline description
    ```
    On ajoute un ```-history``` on affichera les données n'étant plus moralement dans la base.
    Et un ```-id id``` ou ```-name name``` permettant de n'affiche que le/les refs concernées.
2. *hierarchy* :
    Input : ```tag_hierarchy``` ou ```tag_hierarchy "nom_tag"```
        pour le deuxième on n'affichera que sa descendance.
    Output : ???   
3. La hiérarchie étendue des tags : 
    Input : ```hierarchy -e```
    Output : `
    ??? dans on ajoute les réferences aux  feuilles de la hiérarchie
4. Liste des entrées qui vont bientôt périmées : 
    Input : ```list_entries -expiration delay_en_nombre_de_jour_avant_expiration```
    Outpu : même chose que pour *list\_entries* sans option
