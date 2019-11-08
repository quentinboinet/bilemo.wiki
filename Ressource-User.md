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
* get => récupère tous les champs exceptés password et clientId. Ce dernier n'est en effet pas requis car le client connecté récupère uniquement les User lui étant associés.
2. Collection
* get => récupère tous les champs exceptés password et clientId. Ce dernier n'est en effet pas requis car le client connecté récupère uniquement les User lui étant associés.
* post => username, email, password, firstName, lastName.

### Filtres :
* Par username : partial
* Par email : partial
* Pagination : 10 items/page
### Validation : 
* username : not blank (message = "Le nom d'utilisateur ne peut être vide."), longueur min 2 (message = "Le nom d'utilisateur doit contenir au minimum 2 caractères.")
* email : not blank (message = "L'adresse e-mail ne peut pas être vide."), type email (message = "L'adresse e-mail n'est pas sous un format correct.")
* password : not blank (message = "Le mot de passe ne peut être vide."), longueur min 5 (message = "Le mot de passe doit contenir au minimum 5 caractères.")
* firstName : longueur min 2 (message = "Le prénom doit contenir au minimum 2 caractères.")
* lastName : longueur min 2 (message = "Le nom de famille doit contenir au minimum 2 caractères.")
