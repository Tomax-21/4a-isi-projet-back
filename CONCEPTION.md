# Conception : Pol-eat-heck


Équipe : `Thomas Millet`, `Pierre Mirjolet`, `Mathis Lançon`


Dépôts : [4a-isi-projet-back](https://github.com/Tomax-21/4a-isi-projet-back), [4a-isi-projet-db](https://github.com/Tomax-21/4a-isi-projet-db), [4a-isi-projet-front](https://github.com/Tomax-21/4a-isi-projet-front)


---


## 1. Conception globale du projet


### 1.1 Architecture


Dans notre application, nous avons trois briques qui communiquent entre elles : Le front, le back et l'api.
- le front communique avec le back en appellant son API (section 3)
- le back lit et écrit dans une base SQLite.


```mermaid
flowchart LR
    U[Visiteur / Utilisateur / Admin] -->|HTTP GET pages statiques| B
    U -->|fetch JSON + token| B[Back-end<br/>FastAPI]
    B -->|SQLModel / SQLAlchemy| D[(SQLite<br/>database.db)]
    CLI[CLI Python<br/>createAdmin] --> D
```


### 1.2 Répartition du travail


| Personne | Partie | Tâches principales |
|---|---|---|
| Pierre | Base de données | Schéma SQLite, modèles SQLModel, jeu de données de test, CLI admin |
| Thomas| Back-end | Routes FastAPI, authentification, règles de gestion |
| Mathis | Front-end | Pages publiques, connexion, commande, interface admin |


### 1.3 Acteurs
Nous avons trois types d'utilisateur pour notre application :
- Les visiteurs (personne non connectée) : consultent les produits et les menus.
- Les utilisateurs (personne connectée) : ils peuvent passer des commandes et les consulter, et changer leur mot de passe. Ils peuvent aussi faire tout ce que le visiteur peut faire.
- Les administrateurs : ils gèrent les produits, les stocks, menus, commandes, jours de fermeture, et les blocages de compte utilisateurs.


### 1.4 Flux principaux


**Création d'un compte**


```mermaid
sequenceDiagram
    participant F as Front
    participant B as Back (FastAPI)
    participant D as SQLite


    F->>B: POST /users {username}
   
    alt username invalide
        B-->>F: 400 Bad Request ("invalid username")
    else username valide
        B->>D: SELECT * FROM users WHERE username = ?
        D-->>B: Résultat (User ou None)


        alt utilisateur déjà existant
            B-->>F: 409 Conflict ("username already taken")
        else compte non existant
            Note over B: Génération du mot de passe aléatoire + hash
            B->>D: INSERT INTO users (username, password_hash, role="user")
            D-->>B: Commit + ID généré
            B-->>F: 201 Created {id, username, password}
            Note over F: Affiche le mot de passe à l'utilisateur
        end
    end
```


**Connexion**


```mermaid
sequenceDiagram
    participant F as Front
    participant B as Back (FastAPI)
    participant D as SQLite


    F->>B: POST /auth/login {username, password}
    B->>D: SELECT * FROM users WHERE username = ?
    D-->>B: Résultat (User ou None)


    alt user introuvable OU mot de passe invalide
        B-->>F: 401 Unauthorized ("wrong username or password")
    else user.is_blocked == True
        B-->>F: 403 Forbidden ("account blocked")
    else authentification réussie
        Note over B: Génération du token (create_token)
        B-->>F: 200 OK {access_token, role}
        Note over F: Stocke token et role (localStorage)
    end
```
**Commande**


```mermaid
sequenceDiagram
    participant F as Front
    participant B as Back (FastAPI)
    participant D as SQLite
    F->>B: POST /orders {pickup_at, products[], menus[]} + token 
    B->>B: vérifie token, compte non bloqué
    B->>D: jour fermé ? menu dispo ? stock suffisant ?
    D-->>B: données
    alt tout est valide
        B->>D: INSERT order + order_product + order_menu, décrémente le stock
        B-->>F: 201 {order}
    else invalide
        B-->>F: 400 / 409 {message}
    end
```


---


## 2. Conception de la base de données


### 2.1 UML


```mermaid
classDiagram
    class UserRole {
        <<enumeration>>
        ADMIN = "admin"
        USER = "user"
    }


    class OrderStatus {
        <<enumeration>>
        PENDING = "pending"
        READY = "ready"
        PICKED_UP = "picked_up"
        CANCELLED = "cancelled"
        NOT_HONORED = "not_honored"
    }


    class User {
        +int id
        +str username
        +str password_hash
        +UserRole role
        +bool is_blocked
        +bool must_change_password
        +datetime created_at
    }


    class Product {
        +int id
        +str name
        +str description
        +Decimal price
        +int quantity
        +bool is_available
        +bool is_deleted
    }


    class Menu {
        +int id
        +str name
        +str description
        +Decimal price
        +bool is_available
        +date start_date
        +date end_date
        +bool is_deleted
    }


    class MenuProduct {
        +int menu_id
        +int product_id
    }


    class Order {
        +int id
        +int user_id
        +datetime ordered_at
        +datetime pickup_at
        +OrderStatus status
    }


    class OrderProduct {
        +int order_id
        +int product_id
        +int quantity
        +Decimal unit_price
    }


    class OrderMenu {
        +int order_id
        +int menu_id
        +int quantity
        +Decimal unit_price
    }


    class ClosedDay {
        +int id
        +date date
        +str reason
    }


    User --> UserRole
    Order --> OrderStatus


    User "1" --> "0..*" Order : passe
    Order "1" *-- "0..*" OrderProduct : product_lines
    Order "1" *-- "0..*" OrderMenu : menu_lines
    Product "1" <-- "0..*" OrderProduct : concerne
    Menu "1" <-- "0..*" OrderMenu : concerne


    Menu "1" *-- "0..*" MenuProduct
    Product "1" *-- "0..*" MenuProduct
```


### 2.2 Choix de conception


- Les lignes de commande sont séparées en deux tables d'association dédiées (`order_products` et `order_menus`) avec des clés primaires composées (`order_id` + `product_id` ou `order_id` + `menu_id`), ce qui évite d'avoir des colonnes `NULL` et garantit qu'un même article n'apparaît qu'une seule fois par commande.
- `unit_price` est copié dans `order_products` et `order_menus` au moment de la réservation afin de figer le prix payé, même si le tarif du produit ou du menu est modifié par la suite.
- Les suppressions de produits et de menus utilisent le *soft delete* (`is_deleted = True`) pour conserver intact l'historique des commandes passées.
- Le mot de passe n'est jamais stocké en clair, uniquement sous forme d'empreinte cryptographique (`password_hash`), et `must_change_password` permet d'inciter l'utilisateur à renouveler le mot de passe généré aléatoirement à l'inscription.
- `closed_days` est une table dédiée (une ligne = une date unique fermée avec un motif optionnel) consultée avant la validation de toute réservation.
- `status = not_honored` dans `orders` permet à l'administrateur d'identifier les commandes non récupérées afin de bloquer le compte concerné (`is_blocked = True`).
- Le fichier `poleat.db` n'est pas versionné (ignoré via `.gitignore`). Seul le code des modèles SQLModel, le script CLI de création d'administrateur (`createAdmin.py`) et le script de données de test (`seedData.py`) sont versionnés.


---


## 3. Conception du back-end


### 3.1 Structure du projet


```
4a-isi-projet-back/
├── .gitmodules                      
├── requirements.txt
├── static/<-- [SUBMODULE] 4a-isi-projet-front
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   ├── api.js
│   │   ├── auth.js
│   │   ├── login.js
│   │   ├── products.js
│   │   ├── menus.js
│   │   ├── cart.js
│   │   ├── account.js
│   │   └── admin.js
│   ├── index.html
│   ├── products.html
│   ├── menus.html
│   ├── login.html
│   ├── cart.html
│   ├── account.html
│   └── admin.html
└── app/
    ├── __init__.py
    ├── main.py                      
    ├── security.py  
    ├── routers/<-- Routes API
        ├── __init__.py
        ├── auth.py
        ├── closures.py
        ├── menus.py
        ├── orders.py
        ├── products.py
        └── users.py
    └── db/<-- [SUBMODULE] 4a-isi-projet-db
        ├── models.py
        ├── database.py
        ├── create_admin.py
        └── seed.py


```




### 3.2 Liste des routes


| Méthode | Route | Accès | Description |
|---|---|---|---|
| POST | `/auth/login` | public | Connexion, renvoie un token et le rôle |
| POST | `/users` | public | Création de compte (`username`), renvoie le mot de passe généré **une seule fois** |
| PATCH | `/users/me/password` | user | Changer son mot de passe |
| GET | `/users` | admin | Liste des utilisateurs |
| PATCH | `/users/{user_id}/block` | admin | Bloquer / débloquer un compte |
| GET | `/products` | public | Liste des produits |
| GET | `/products/{product_id}` | public | Détail d'un produit |
| POST | `/products` | admin | Créer un produit |
| PUT | `/products/{id}` | admin | Modifier un produit |
| DELETE | `/products/{product_id}` | admin | Supprimer un produit |
| GET | `/menus` | public | Liste des menus (filtre possible `?date=`) |
| GET | `/menus/{menu_id}` | public | Détail d'un menu |
| POST | `/menus` | admin | Créer un menu (avec ses produits et sa disponibilité) |
| PUT | `/menus/{menu_id}` | admin | Modifier un menu |
| DELETE | `/menus/{menu_id}` | admin | Supprimer un menu |
| GET | `/closures` | public | Liste des jours de fermeture (filtre possible `?date=`) |
| POST | `/closures` | admin | Ajouter un jour de fermeture |
| DELETE | `/closures/{menu_id}` | admin | Supprimer un jour de fermeture |
| POST | `/orders` | user | Passer une commande |
| GET | `/orders/me` | user | Lister mes commandes |
| PATCH | `/orders/{order_id}/cancel` | user | Annuler ma commande (`pending` uniquement) |
| GET | `/orders` | admin | Lister toutes les commandes (filtre possible `?status=`) |
| PATCH | `/orders/{ordier_id}/status` | admin | Changer le statut (`ready`, `picked_up`, `not_honored`) |


### 3.3 Règles de gestion


1. Un compte bloqué ne peut ni se connecter ni commander.
2. Une commande est refusée si : le jour de retrait est un jour fermé, le menu n'est pas disponible à cette date, ou le stock est insuffisant.
3. Le stock est décrémenté à la création de la commande, et remis à jour en cas d'annulation.
4. Le mot de passe généré est aléatoire (module `secrets`) et affiché une seule fois.
5. Le paiement n'est pas géré (réglé sur place).
6. La création d'un admin se fait uniquement par ligne de commande : `python -m app.db.createAdmin <username> <password>`.


### 3.4 Authentification


- Connexion par `username` / `mot de passe`, hash avec bcrypt.
- Le back renvoie un token JWT, le front l'envoie dans l'en-tête `Authorization: Bearer <token>`.
- Deux dépendances FastAPI : `get_current_user` et `require_admin`.


### 3.5 Codes d'erreur


| Code | Cas |
|---|---|
| 400 | Données invalides |
| 401 | Non connecté / mauvais identifiants |
| 403 | Compte bloqué ou pas admin |
| 404 | Ressource introuvable |
| 409 | Conflit (stock insuffisant, username déjà pris) |
| 500 | Erreur coté serveur




---


## 4. Conception front-end


### 4.1 Pages


| Page | Accès | Contenu |
|---|---|---|
| `index.html` | public | Présentation du service, fonctionnement (réservation en ligne, paiement sur place) et liens de navigation |
| `products.html` | public / admin | Catalogue des produits disponibles, ajout au panier (user) et gestion des produits/stocks (admin) |
| `menus.html` | public / admin | Catalogue des menus (avec dates de disponibilité), ajout au panier (user) et gestion des menus (admin) |
| `login.html` | public (invité) | Connexion et création de compte (affichage unique du mot de passe généré), redirection vers `index.html` si déjà connecté |
| `cart.html` | user | Gestion du panier, calcul du total, choix du créneau de retrait et validation de la commande |
| `account.html` | user | Historique des commandes, annulation des commandes et changement de mot de passe |
| `admin.html` | admin | Gestion des jours de fermeture, blocage/déblocage des comptes utilisateurs et suivi/changement de statut des commandes |


### 4.2 Structure


```
4a-isi-projet-front/
├── index.html
├── products.html
├── menus.html
├── login.html
├── cart.html
├── account.html
├── admin.html
├── css/
│   └── style.css
└── js/
    ├── api.js        # Fonction centralisée apiRequest() (fetch, en-tête avec token, gestion des erreurs et 401)
    ├── auth.js       # Session (token/role en localStorage), gardes d'accès, affichage par rôle et déconnexion
    ├── login.js      # Formulaire de connexion et création de compte
    ├── products.js   # Affichage des produits, ajout au panier et actions d'administration
    ├── menus.js      # Affichage des menus, ajout au panier et actions d'administration
    ├── cart.js       # Gestion du panier local, sélection de l'heure de retrait et envoi de la commande
    ├── account.js    # Historique des commandes, annulation et modification du mot de passe
    └── admin.js      # Administration des jours de fermeture, des utilisateurs et des statuts de commande


```


### 4.3 Principes


- Tous les appels au back passent par `api.js` pour ne pas répéter le code `fetch` et pour envoyer le token. 
- Les listes sont affichées avec des `<template>` HTML et remplies via `.textContent`.
- Le token est gardé en `localStorage`. Si l'API répond 401, on renvoie vers `login.html`.
- Le panier est stocké côté front (`localStorage`) jusqu'à la validation de la commande sur `cart.html`. 
- L'interface et l'accès aux pages s'adaptent au rôle via `auth.js` (masquage des éléments admin et redirections), la vraie vérification restant faite côté back. 


---




## JWT
"sub" (Subject) : Qui est l'utilisateur (son ID, son email, son UUID).
"exp" (Expiration Time) : Quand le token expire (vérifié automatiquement par jwt.decode()).
"iat" (Issued At) : Quand le token a été créé.


---


## 5 Doc API
### 5.1 - Authentification


#### 5.1.1 - Connexion


| Client request | |
|---|---|
| URL | `/auth/login` |
| Method | POST |
| Content-Type | application/json |
| Body | <pre>{<br/> username : string,<br/> password : string <br/>}</pre> |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>{<br/> access_token : string,<br/> role : string <br/>}</pre> |
| Response Code | 200 – OK : login successful<br>401 – Unauthorized : wrong username or password<br>403 – Forbidden : account blocked<br>500 – Internal server error |


---


### 5.2 - Utilisateurs


#### 5.2.1 - Créer un compte


| Client request | |
|---|---|
| URL | `/users` |
| Method | POST |
| Content-Type | application/json |
| Body | <pre>{<br/> username : string <br/>}</pre> |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>{<br/> id : number,<br/> username : string,<br/> password : string <br/>}</pre> (mot de passe généré, affiché **une seule fois**) |
| Response Code | 201 – Created : account created<br>400 – Bad request : invalid username<br>409 – Conflict : username already taken<br>500 – Internal server error |


#### 5.2.2 - Changer son mot de passe


| Client request | |
|---|---|
| URL | `/users/me/password` |
| Method | PATCH |
| Authorization | Bearer *security_token* |
| Content-Type | application/json |
| Body | <pre>{<br/> old_password : string,<br/> new_password : string <br/>}</pre> |
| **Server response** | |
| Content-Type | application/json |
| Body | `{ message : string }` |
| Response Code | 200 – OK : password changed<br>400 – Bad request : old password incorrect or new password invalid<br>401 – Unauthorized : invalid security token<br>500 – Internal server error |


#### 5.2.3 - Lister les utilisateurs (Admin)


| Client request | |
|---|---|
| URL | `/users` |
| Method | GET |
| Authorization | Bearer *security_token* (admin) |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>[ {<br/> id : number,<br/> username : string,<br/> role : string,<br/> is_blocked : boolean <br/>} ]</pre> |
| Response Code | 200 – OK<br>401 – Unauthorized : invalid security token<br>403 – Forbidden : admin only<br>500 – Internal server error |


#### 5.2.4 - Bloquer / débloquer un utilisateur (Admin)


| Client request | |
|---|---|
| URL | `/users/{user_id}/block` |
| Method | PATCH |
| Authorization | Bearer *security_token* (admin) |
| Content-Type | application/json |
| Body | `{ is_blocked : boolean }` |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>{<br/> id : number,<br/> username : string,<br/> role : string,<br/> is_blocked : boolean <br/>}</pre> |
| Response Code | 200 – OK : user updated<br>401 – Unauthorized : invalid security token<br>403 – Forbidden : admin only<br>404 – Not found : can't find user<br>500 – Internal server error |


---


### 5.3 - Produits


#### 5.3.1 - Lister les produits


| Client request | |
|---|---|
| URL | `/products` |
| Method | GET |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>[ {<br/> id : number,<br/> name : string,<br/> description : string,<br/> price : number,<br/> stock : number,<br/> is_available : boolean <br/>} ]</pre> |
| Response Code | 200 – OK<br>500 – Internal server error |


#### 5.3.2 - Détail d'un produit


| Client request | |
|---|---|
| URL | `/products/{product_id}` |
| Method | GET |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>{<br/> id : number,<br/> name : string, <br/> description : string,<br/> price : number,<br/> stock : number,<br/> is_available : boolean <br/>}</pre> |
| Response Code | 200 – OK<br>404 – Not found : can't find product<br>500 – Internal server error |


#### 5.3.3 - Créer un produit (Admin)


| Client request | |
|---|---|
| URL | `/products` |
| Method | POST |
| Authorization | Bearer *security_token* (admin) |
| Content-Type | application/json |
| Body | <pre>{<br/> name : string,<br/> description : string,<br/> price : number,<br/> stock : number,<br/> is_available : boolean <br/>}</pre> |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>{<br/> id : number,<br/> name : string,<br/> description : string,<br/> price : number,<br/> stock : number,<br/> is_available : boolean <br/>}</pre> |
| Response Code | 201 – Created : product created<br>400 – Bad request : invalid data<br>401 – Unauthorized : invalid security token<br>403 – Forbidden : admin only<br>500 – Internal server error |


#### 5.3.4 - Modifier un produit (Admin)


| Client request | |
|---|---|
| URL | `/products/{product_id}` |
| Method | PUT |
| Authorization | Bearer *security_token* (admin) |
| Content-Type | application/json |
| Body | <pre>{<br/> name : string,<br/> description : string,<br/> price : number,<br/> stock : number,<br/> is_available : boolean <br/>}</pre> |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>{<br/> id : number,<br/> name : string,<br/> description : string,<br/> price : number,<br/> stock : number,<br/> is_available : boolean <br/>}</pre> |
| Response Code | 200 – OK : product updated<br>400 – Bad request : invalid data<br>401 – Unauthorized : invalid security token<br>403 – Forbidden : admin only<br>404 – Not found : can't find product<br>500 – Internal server error |


#### 5.3.5 - Supprimer un produit (Admin)


| Client request | |
|---|---|
| URL | `/products/{product_id}` |
| Method | DELETE |
| Authorization | Bearer *security_token* (admin) |
| **Server response** | |
| Body | (vide) |
| Response Code | 204 – No content : product deleted<br>401 – Unauthorized : invalid security token<br>403 – Forbidden : admin only<br>404 – Not found : can't find product<br>500 – Internal server error |


---


### 5.4 - Menus


#### 5.4.1 - Lister les menus


Paramètre optionnel : `?date=YYYY-MM-DD` pour ne garder que les menus disponibles ce jour-là.


| Client request | |
|---|---|
| URL | `/menus` |
| Method | GET |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>[ {<br/> id : number,<br/> name : string,<br/> description : string,<br/> price : number,<br/> start_date : string,<br/> end_date : string,<br/> products : [ {<br/>  id : number,<br/>  name : string } ] <br/>} ]</pre> |
| Response Code | 200 – OK<br>400 – Bad request : invalid date<br>500 – Internal server error |


#### 5.4.2 - Détail d'un menu


| Client request | |
|---|---|
| URL | `/menus/{menu_id}` |
| Method | GET |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>{<br/> id : number,<br/> name : string,<br/> description : string,<br/> price : number,<br/> start_date : string,<br/> end_date : string,<br/> products : [ {<br/>  id : number,<br/>  name : string<br/> } ]<br/>}</pre> |
| Response Code | 200 – OK<br>404 – Not found : can't find menu<br>500 – Internal server error |


#### 5.4.3 - Créer un menu (Admin)


`availability_type` vaut `permanent`, `day` ou `week`. `start_date` et `end_date` peuvent être `null` si le menu est permanent.


| Client request | |
|---|---|
| URL | `/menus` |
| Method | POST |
| Authorization | Bearer *security_token* (admin) |
| Content-Type | application/json |
| Body | <pre>{<br/> name : string,<br/> description : string,<br/> price : number,<br/> start_date : string,<br/> end_date : string,<br/> product_ids : [ number ] <br/>}</pre> |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>{<br/> id : number,<br/> name : string,<br/> description : string,<br/> price : number,<br/> start_date : string,<br/> end_date : string,<br/> products : [ {<br/>  id : number,<br/>  name : string<br/> } ] <br/>}</pre> |
| Response Code | 201 – Created : menu created<br>400 – Bad request : invalid data<br>401 – Unauthorized : invalid security token<br>403 – Forbidden : admin only<br>404 – Not found : can't find one of the products<br>500 – Internal server error |




#### 5.4.4 - Modifier un menu (Admin)


| Client request | |
|---|---|
| URL | `/menus/{menu_id}` |
| Method | PUT |
| Authorization | Bearer *security_token* (admin) |
| Content-Type | application/json |
| Body | <pre>{<br/> name : string,<br/> description : string,<br/> price : number,<br/> start_date : string,<br/> end_date : string,<br/> product_ids : [ number ] <br/>}</pre> |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>{<br/> id : number,<br/> name : string,<br/> description : string,<br/> price : number,<br/> start_date : string,<br/> end_date : string,<br/> products : [ {<br/>  id : number,<br/>  name : string<br/> } ] <br/>}</pre> |
| Response Code | 200 – OK : menu updated<br>400 – Bad request : invalid data<br>401 – Unauthorized : invalid security token<br>403 – Forbidden : admin only<br>404 – Not found : can't find menu<br>500 – Internal server error |


#### 5.4.5 - Supprimer un menu (Admin)


| Client request | |
|---|---|
| URL | `/menus/{menu_id}` |
| Method | DELETE |
| Authorization | Bearer *security_token* (admin) |
| **Server response** | |
| Body | (vide) |
| Response Code | 204 – No content : menu deleted<br>401 – Unauthorized : invalid security token<br>403 – Forbidden : admin only<br>404 – Not found : can't find menu<br>500 – Internal server error |


---


### 5.5 - Jours de fermeture


#### 5.5.1 - Lister les jours de fermeture


Paramètre optionnel : `?date=YYYY-MM-DD` pour ne garder que les jours fermés à partir de ce jour-là.


| Client request | |
|---|---|
| URL | `/closures` |
| Method | GET |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>[ {<br/> id : number,<br/> date : string,<br/> reason : string<br/>} ]</pre> |
| Response Code | 200 – OK<br>500 – Internal server error |


#### 5.5.2 - Ajouter un jour de fermeture Admin


| Client request | |
|---|---|
| URL | `/closures` |
| Method | POST |
| Authorization | Bearer *security_token* (admin) |
| Content-Type | application/json |
| Body | <pre>{<br/> date : string,<br/> reason : string <br/>}</pre> |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>{<br/> id : number,<br/> date : string,<br/> reason : string<br/>}</pre> |
| Response Code | 201 – Created : closure added<br>400 – Bad request : invalid date<br>401 – Unauthorized : invalid security token<br>403 – Forbidden : admin only<br>409 – Conflict : date already closed<br>500 – Internal server error |


#### 5.5.3 - Supprimer un jour de fermeture Admin


| Client request | |
|---|---|
| URL | `/closures/{closure_id}` |
| Method | DELETE |
| Authorization | Bearer *security_token* (admin) |
| **Server response** | |
| Body | (vide) |
| Response Code | 204 – No content : closure deleted<br>401 – Unauthorized : invalid security token<br>403 – Forbidden : admin only<br>404 – Not found : can't find closure<br>500 – Internal server error |


---


### 5.6 - Commandes


`status` vaut `pending`, `ready`, `picked_up`, `not_honored` ou `cancelled`.
 
```mermaid
stateDiagram-v2
    direction LR


    pending --> ready : Préparation terminée
    pending --> cancelled : Le client annule avant


    ready --> picked_up : Le client est venu
    ready --> not_honored : Le client n'est pas venu


```




`pickup_at` est la date et l'heure de retrait choisies par le client (ex : `2026-11-25T12:30:00`). Elle doit être dans le futur et ne pas tomber un jour de fermeture.
Une commande contient au moins un produit ou un menu : `products` et `menus` sont deux listes distinctes (l'une des deux peut être vide).
`unit_price` est le prix au moment de la commande, `total` est la somme de `unit_price × quantity`.


| Client request | |
|---|---|
| URL | `/orders` |
| Method | POST |
| Authorization | Bearer *security_token* |
| Content-Type | application/json |
| Body | <pre>{<br/> pickup_at : string,<br/> products : [ {<br/>  product_id : number,<br/>  quantity : number<br/> } ],<br/> menus : [ {<br/>  menu_id : number,<br/>  quantity : number<br/> } ]<br/>}</pre> |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>{<br/> id : number,<br/> user_id : number,<br/> ordered_at : string,<br/> pickup_at : string,<br/> status : string,<br/> products : [ {<br/>  product_id : number,<br/>  name : string,<br/>  quantity : number,<br/>  unit_price : number<br/> } ],<br/> menus : [ {<br/>  menu_id : number,<br/>  name : string,<br/>  quantity : number,<br/>  unit_price : number<br/> } ],<br/> total : number<br/>}</pre> |
| Response Code | 201 – Created : order registered<br>400 – Bad request : empty order, quantity < 1, same product or menu twice, pickup in the past, closed day or menu not available at this date<br>401 – Unauthorized : invalid security token<br>403 – Forbidden : account blocked<br>404 – Not found : can't find product or menu<br>409 – Conflict : product not available or not enough stock<br>422 – Unprocessable : invalid format (ex : `pickup_at` is not a date)<br>500 – Internal server error |
 
#### 5.6.2 - Lister mes commandes
 
Les commandes sont triées de la plus récente à la plus ancienne.
 
| Client request | |
|---|---|
| URL | `/orders/me` |
| Method | GET |
| Authorization | Bearer *security_token* |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>[ {<br/> id : number,<br/> user_id : number,<br/> ordered_at : string,<br/> pickup_at : string,<br/> status : string,<br/> products : [ {<br/>  product_id : number,<br/>  name : string,<br/>  quantity : number,<br/>  unit_price : number<br/> } ],<br/> menus : [ {<br/>  menu_id : number,<br/>  name : string,<br/>  quantity : number,<br/>  unit_price : number<br/> } ],<br/> total : number<br/>} ]</pre> |
| Response Code | 200 – OK<br>401 – Unauthorized : invalid security token<br>403 – Forbidden : account blocked<br>500 – Internal server error |
 
#### 5.6.3 - Annuler ma commande
 
Seule une commande `pending` peut être annulée. Le stock des produits est remis à jour.
 
| Client request | |
|---|---|
| URL | `/orders/{order_id}/cancel` |
| Method | PATCH |
| Authorization | Bearer *security_token* |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>{<br/> id : number,<br/> status : string <br/>}</pre> |
| Response Code | 200 – OK : order cancelled, stock restored<br>401 – Unauthorized : invalid security token<br>403 – Forbidden : not your order<br>404 – Not found : can't find order<br>409 – Conflict : order is not pending<br>500 – Internal server error |
 
 
#### 5.6.4 - Lister toutes les commandes (Admin)
 
Paramètre optionnel : `?status=pending` (ou `ready`, `picked_up`, `not_honored`, `cancelled`).
Les commandes sont triées par heure de retrait (`pickup_at`).
 
| Client request | |
|---|---|
| URL | `/orders` |
| Method | GET |
| Authorization | Bearer *security_token* (admin) |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>[ {<br/> id : number,<br/> user_id : number,<br/> ordered_at : string,<br/> pickup_at : string,<br/> status : string,<br/> products : [ {<br/>  product_id : number,<br/>  name : string,<br/>  quantity : number,<br/>  unit_price : number<br/> } ],<br/> menus : [ {<br/>  menu_id : number,<br/>  name : string,<br/>  quantity : number,<br/>  unit_price : number<br/> } ],<br/> total : number<br/>} ]</pre> |
| Response Code | 200 – OK<br>401 – Unauthorized : invalid security token<br>403 – Forbidden : admin only<br>422 – Unprocessable : unknown status<br>500 – Internal server error |
 
#### 5.6.5 - Changer le statut d'une commande (Admin)


 
| Client request | |
|---|---|
| URL | `/orders/{order_id}/status` |
| Method | PATCH |
| Authorization | Bearer *security_token* (admin) |
| Content-Type | application/json |
| Body | <pre>{ <br/> status : string <br/>}</pre> (`ready`, `picked_up` ou `not_honored`) |
| **Server response** | |
| Content-Type | application/json |
| Body | <pre>{<br> id : number,<br> status : string<br>}</pre>|
| Response Code | 200 – OK : status updated<br>400 – Bad request : status not allowed (`pending` or `cancelled`)<br>401 – Unauthorized : invalid security token<br>403 – Forbidden : admin only<br>404 – Not found : can't find order<br>409 – Conflict : order already closed (picked_up, not_honored or cancelled)<br>422 – Unprocessable : unknown status<br>500 – Internal server error |
 
 
---






## 6. Déploiement





---


## 7. Extension : analyse


### 7.1 Sécurité


- Passer en HTTPS.
- Limiter les tentatives de connexion (anti brute-force) et verrouiller temporairement le compte.
- Forcer le changement du mot de passe généré à la première connexion.
- Échapper les données affichées dans le front (anti XSS)
- Ne jamais versionner de secret (clé JWT dans une variable d'environnement).


### 7.2 Extensibilité


- Ajouter la route /logout
- Possibilité de supprimer un user
- Passage de SQLite à PostgreSQL
- Ajout futur : notifications par email, paiement en ligne, rôles supplémentaires.


### 7.3 Résilience


- Sauvegardes régulières du fichier SQLite (script cron).
- Transactions pour la création de commande (stock + commande ensemble, sinon rollback).
- Logs
- Redémarrage automatique en cas de problèmes.
- Tests automatisés (pytest)
- Réplication
- Load balancing

