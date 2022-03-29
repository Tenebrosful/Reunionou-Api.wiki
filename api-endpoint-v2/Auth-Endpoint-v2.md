# Auth Endpoint

*Racine: `/api/auth`*

## /

*Chemin complet: `/api/auth`*

### `POST`

**Description**

Authentifie un utilisateur

**Données du Body**

|    Clé     |   Type   |        Description        |    Exemple    | Par défaut |  Notes   |
| :--------: | :------: | :-----------------------: | :-----------: | :--------: | :------: |
|  `login`   | `string` |  Login de l'utilisateur   |  JeanMarc73   |            | `Requis` |
| `password` | `string` | Mot de passe (non-crypté) | incroyablemdp |            | `Requis` |

**Exemple**

```json
{
  "password": "incroyablemdp",
  "login": "jean-marc",
}
```

**Données retournées**

Nouvel utilisateur créé

|          Clé          |   Type   |                  Description                   |               Exemple                | Par défaut | Notes |
| :-------------------: | :------: | :--------------------------------------------: | :----------------------------------: | :--------: | :---: |
|        `user`         | `object` |            Compte de l'utilisateur             |                                      |            |       |
|       `user.id`       | `string` |             UUID de l'utilisateur              | 339768db-a936-11ec-baf8-0242ac160002 |            |       |
| `user.last_connexion` |  `Date`  | Date de la dernière connexion de l'utilisateur |       2022-03-21T16:44:40.000Z       |            |       |
|    `user.username`    | `string` |              Nom de l'utilisateur              |              JeanMarc73              |            |       |
|     `user.token`      | `string` |               Token de connexion               |                                      |            |       |

**Exemple**

```json
{
  "user": {
    "id": "5cd0fd17-0e78-4320-89c6-0cb02721b72c",
    "isAdmin": false,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVjZDBmZDE3LTBlNzgtNDMyMC04OWM2LTBjYjAyNzIxYjcyYyIsImlzQWRtaW4iOmZhbHNlLCJsYXN0X2Nvbm5leGlvbiI6IjIwMjItMDMtMjlUMTE6MTg6NDUuNzM5WiIsImlhdCI6MTY0ODU1MjcyNSwiZXhwIjoxNjQ4NTU5OTI1fQ.zHEI6x0nQxW0UpUXixs0rtCA7mdg5BR_qKRcPtd4eN4",
    "username": "Test API"
  }
}
```

## /inscription

*Chemin complet: `/api/auth/inscription`*

### `POST`

**Description**

Inscription d'un nouvel utilisateur

**Données du Body**

|      Clé       |   Type   |               Description                |       Exemple        | Par défaut |  Notes   |
| :------------: | :------: | :--------------------------------------: | :------------------: | :--------: | :------: |
|    `login`     | `string` |          Login de l'utilisateur          |      JeanMarc73      |            | `Requis` |
|   `password`   | `string` |        Mot de passe (non-crypté)         |    incroyablemdp     |            | `Requis` |
|   `username`   | `string` |           Nom de l'utilisateur           | Jean Marc Incroyable |            | `Requis` |
| `default_mail` | `string` | Adresse mail par défaut de l'utilisateur |     test@test.fr     |   `null`   |          |

```json
{
    "login": "testapi",
    "password": "incroyable",
    "username": "Test API",
    "default_mail": "test@gmail.com"  
}
```

**Données retournées**

Nouvel utilisateur créé

|          Clé          |   Type   |                  Description                   |               Exemple                | Par défaut | Notes |
| :-------------------: | :------: | :--------------------------------------------: | :----------------------------------: | :--------: | :---: |
|        `user`         | `object` |            Compte de l'utilisateur             |                                      |            |       |
|       `user.id`       | `string` |             UUID de l'utilisateur              | 339768db-a936-11ec-baf8-0242ac160002 |            |       |
| `user.last_connexion` |  `Date`  | Date de la dernière connexion de l'utilisateur |       2022-03-21T16:44:40.000Z       |            |       |
|    `user.username`    | `string` |              Nom de l'utilisateur              |              JeanMarc73              |            |       |
|     `user.token`      | `string` |               Token de connexion               |                                      |            |       |

**Exemple**

```json
{
  "user": {
    "id": "5cd0fd17-0e78-4320-89c6-0cb02721b72c",
    "isAdmin": false,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6IjVjZDBmZDE3LTBlNzgtNDMyMC04OWM2LTBjYjAyNzIxYjcyYyIsImlzQWRtaW4iOmZhbHNlLCJsYXN0X2Nvbm5leGlvbiI6IjIwMjItMDMtMjlUMTE6MTg6NDUuNzM5WiIsImlhdCI6MTY0ODU1MjcyNSwiZXhwIjoxNjQ4NTU5OTI1fQ.zHEI6x0nQxW0UpUXixs0rtCA7mdg5BR_qKRcPtd4eN4",
    "username": "Test API"
  }
}
```