# User

Contient la liste des utilisateurs inscrits liés à un client de BileMo.
Ils ne vont pas interagir avec l'API mais les clients de BileMo pourront y avoir accès.
### Attributs : 
* id
* username : string 50 not null, le nom d'utilisateur
* email : string 100 not null, l'adresse e-mail de l'utilisateur
* password : string not null, mot de passe pour l'authentification
* firstName : string 50, le prénom de l'utilisateur
* lastName : string 50, le nom de famille de l'utilisateur
* clientId : le lien vers une ressource de type Client

### Opérations :
1. Item
* get => récupère uniquement "name" et uniquement autorisée pour l'intégration en tant que subresource dans le requête GET sur Mobile. 
2. Collection
* get => Aucune opération permise sur la collection.

### Filtres :
### Validation :
* name : not blank (message = "Le nom du client ne peut être vide."), longueur min 2 (message = "Le nom du client doit contenir au minimum 2 caractères.")
* email : not blank (message = "L'adresse e-mail ne peut être vide."), type email (message = "L'adresse e-mail n'est pas sous un format correct.") 
