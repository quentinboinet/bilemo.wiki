# Mobile

Contient la liste des produits de BileMo.
### Attributs : 
* id
* brand : integer not null, contient l'id de la marque du mobile (référence à la ressource Brand)
* model : string not null, le nom du modèle du mobile
* year : integer not null, l'année de commercialisation du mobile
* picture : string, contient le lien vers l'image du mobile
* description : text, contient la description du mobile

### Opérations :
1. Item
* get => tous les attributs
2. Collection
* get => tous les attributs SAUF la description

### Filtres : 
* Pagination : 10 items/page
* Par Brand name : exact
* Par model : partial
* Par year : between, lt, lte, gt, gte
* Par ClientMobile price : between, lt, lte, gt, gte
  
### Validation : 
* model : not blank (message = "Le modèle ne peut pas être vide."), longueur min 2 (message = "Le modèle du mobile doit contenir au minimum 2 caractères.")
* description : longueur min 50 (message = "La description du mobile doit contenir au minimum 50 caractères.")
* year : not blank (message = "L'année du mobile ne peut pas être vide."), type integer (message = "L'année du mobile doit être un nombre.")
