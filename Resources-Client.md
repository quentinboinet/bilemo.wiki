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
