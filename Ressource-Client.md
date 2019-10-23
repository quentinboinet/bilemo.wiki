# Client

Contient la liste des clients de BileMo.
Ce sont eux qui auront un accès à l'API via authentification avec JWT.
### Attributs : 
* id
* name : string not null, le nom du client
* email : string not null, l'adresse e-mail du client qui servira aussi de login
* password : string not null, mot de passe pour l'authentification
* roles : string not null, contient les rôles attribués au client

### Opérations :
1. Item
* get => récupère uniquement "name" et uniquement autorisée pour l'intégration en tant que subresource dans le requête GET sur Mobile. 
2. Collection
* Aucune opération permise sur la collection.

### Filtres :
### Validation :
* name : not blank (message = "Le nom du client ne peut être vide."), longueur min 2 (message = "Le nom du client doit contenir au minimum 2 caractères.")
* email : not blank (message = "L'adresse e-mail ne peut être vide."), type email (message = "L'adresse e-mail n'est pas sous un format correct.") 
