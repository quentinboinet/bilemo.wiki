L'authentification est réalisée avec un système de JWT et le bundle LexikJWTAuthenticationBundle.
Cela permet aux clients de BileMo de s'authentifier afin d'accéder aux ressources de l'API.

## Login

Afin d'obtenir un token d'authentification, il faut effectuer la requête de login en POST à l'endpoint /login.
Avec le body au format JSON suivant : 
> {
>
> "email" : "user_email", //email du client
>
> "password" : "user_pwd" //mot de passe du client
>
> }

La réponse donnera au client les informations suivantes : 
* token : le token d'authentification qui devra être envoyé dans toutes les requêtes du client à l'API
* name : le nom du client authentifié
* roles : les rôles que vous detenez avec ce compte