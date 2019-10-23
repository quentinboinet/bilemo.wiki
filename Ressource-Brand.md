# Brand

Contient la liste des marques de mobiles de BileMo.
### Attributs : 
* id
* name : string not null, contient le nom de la marque

### Opérations :
1. Item
* get => uniquement autorisée pour l'intégration en tant que subresource dans le requête GET sur Mobile
2. Collection
* Aucune opération permise sur la collection.

### Filtres : 
  
### Validation :
* name : not blank (message = "La marque ne peut pas être vide."), longueur 2 caractères mini (message = "Le nom de la marque doit contenir au minimum 2 caractères.") 
