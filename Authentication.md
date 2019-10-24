L'authentification est réalisée avec un système de JWT et le bundle LexikJWTAuthenticationBundle.

## Login

Afin d'obtenir un token d'authentification, il faut effectuer la requête de login en POST à l'endpoint /login.
Avec le body au format JSON suivant : 
> {
>
> "email" : "user_email", //votre email
>
> "password" : "user_pwd" //votre mot de passe
>
> }

La réponse vous donnera les informations suivantes : 
* token : le token d'authentification qui devra être envoyé dans toutes vos requêtes à l'API
* roles : les rôles que vous detenez avec ce compte