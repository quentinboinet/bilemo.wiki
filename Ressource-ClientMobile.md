# Client

Correspond à la table d'association entre la ressource Client et la ressource Mobile, étant liées par une relation ManyToMany (un client peut avoir 0 ou plusieurs mobiles, un mobile peut être associé à 0 ou plusieurs clients).
Cela permet de gérer 2 attributs supplémentaires : 
* la quantité de stock que ce client possède avec ce mobile.
* le prix du mobile que ce client affiche.

### Attributs : 
* client : integer not null, contient l'id du client associé à ce mobile.
* mobile : integer not null, contient l'id du mobile associé à ce client.
* stock : integer not null, contient la quantité de stock actuelle de ce mobile pour ce client.
* price : float not null, contient le prix que ce client applique/affiche pour ce mobile.

### Opérations :
Aucune opération permise sur la collection.

### Filtres :
### Validation : 
* stock : not blank (message = "La valeur du stock ne peut être vide."), type integer (message = "Le stock doit être un nombre.")
* price : not blank (message = "Le prix entré ne peut être vide."), type integer (message = "Le prix entré doit être un nombre.")
