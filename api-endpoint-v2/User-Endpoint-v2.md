# User Endpoint

*Racine: `/api/user`*

## /

*Chemin complet: `/api/user`*

### `GET`

`Authentification Administrateur requise`

**Description**

Retourne tous les utilisateurs

**Données retournées**

|            Clé            |    Type    |                           Description                            |               Exemple                | Par défaut | Notes |
| :-----------------------: | :--------: | :--------------------------------------------------------------: | :----------------------------------: | :--------: | :---: |
|          `count`          |  `number`  |                      Nombre d'utilisateurs                       |                  0                   |            |       |
|          `users`          | `object[]` |                           Utilisateurs                           |                                      |            |       |
|     `user.createdAt`      |   `Date`   |                Date de création de l'utilisateur                 |       2022-03-21T16:44:40.000Z       |            |       |
| `user.default_event_mail` |  `string`  | Adresse mail par défaut utilisé lors de la création d'évènements |            test@gmail.com            |   `null`   |       |
|         `user.id`         |  `string`  |                      UUID de l'utilisateur                       | 339768db-a936-11ec-baf8-0242ac160002 |            |       |
|     `user.updatedAt`      |   `Date`   |        Date de la dernière modification de l'utilisateur         |       2022-03-21T16:44:40.000Z       |            |       |
|      `user.username`      |  `string`  |                       Nom de l'utilisateur                       |              JeanMarc73              |            |       |
| `uesr.profile_image_url`  |  `string`  |                    URL de l'image de profile                     |        www.test.com/image.png        |            |       |


**Exemple**

```json
{
  "count": 1,
  "users": [
    {
      "createdAt": "2022-03-21T16:44:40.000Z",
      "default_event_mail": null,
      "id": "339768db-a936-11ec-baf8-0242ac160002",
      "updatedAt": "2022-03-22T12:49:25.000Z",
      "username": "michel43"
    }
  ]
}
```

### `DELETE`

`Authentification Administrateur requise`

**Description**

Supprime tous les utilisateurs inactifs (1 mois et plus) (soft-delete) et soft-delete (dangereux)

**Paramètres**

|      Clé      |   Type    |                    Description                    |      Exemple       |
| :-----------: | :-------: | :-----------------------------------------------: | :----------------: |
| `forceDelete` | `boolean` | Supprime définitivement l'utilisateur (dangereux) | `forceDelete=true` |

## /autocomplete

*Chemin complet: `/api/event`*

### `GET`

**Description**

Retourne une liste des utilisateurs correspondant à la recherche (8 max)

**Paramètres**

|  Clé  |   Type   | Description | Exemple  |
| :---: | :------: | :---------: | :------: |
|  `q`  | `string` |  Recherche  | `q=jean` |

**Données retournées**

|       Clé       |    Type    |             Description             |               Exemple                | Par défaut | Notes |
| :-------------: | :--------: | :---------------------------------: | :----------------------------------: | :--------: | :---: |
|     `count`     |  `number`  | Nombre d'utilisateurs correspondant |                  0                   |            |       |
|     `users`     | `object[]` |            Utilisateurs             |                                      |            |       |
|    `user.id`    |  `string`  |        UUID de l'utilisateur        | 339768db-a936-11ec-baf8-0242ac160002 |            |       |
| `user.username` |  `string`  |          Nom d'utilisateur          |               michel43               |            |       |


**Exemple**

```json
{
  "count": 1,
  "users": [
    {
      "id": "339768db-a936-11ec-baf8-0242ac160002",
      "username": "michel43"
    }
  ]
}
```

## /account

*Chemin complet: `/api/user/account`*

### `GET`

`Authentification Administrateur requise`

**Description**

Retourne la liste de tous les comptes utilisateurs

**Données retournées**

|            Clé             |   Type   |                Description                 | Exemple | Par défaut | Notes |
| :------------------------: | :------: | :----------------------------------------: | :-----: | :--------: | :---: |
|           count            |  number  |             Nombre de comptes              |    0    |            |       |
|        userAccounts        | object[] |            Comptes utilisateurs            |         |            |       |
|   userAccount.createdAt    |   Date   |         Date de création du compte         |         |            |       |
|       userAccount.id       |  string  |               UUID du compte               |         |            |       |
|   userAccount.updatedAt    |   Date   | Date de la dernière modification du compte |         |            |       |
|     userAccount.login      |  string  |              Login du compte               |         |            |       |
|    userAccount.isAdmin     | boolean  | Indique si le compte est un administrateur |         |            |       |
| userAccount.last_connexion |   Date   |  Date de la dernière connexion du compte   |         |            |       |

**Exemple**

```json
{
  "count": 1,
  "userAccounts": [
    {
      "createdAt": "2022-03-28T11:17:52.000Z",
      "id": "8524fa9d-ab7e-11ec-b27d-0242ac160004",
      "isAdmin": false,
      "last_connexion": "2022-03-28T11:20:22.000Z",
      "login": "gerardparmas",
      "updatedAt": "2022-03-28T11:17:52.000Z"
    }
  ]
}
```

## /:id

*Chemin complet: `/api/user/:id`*

### `GET`

`Authentification Utilisateur concerné ou Administrateur requise`

**Description**

Retourne l'utilisateur correspondant au paramètre `id`

**Données retournées**

Utilisateur correspondant

|            Clé            |   Type   |                           Description                            |               Exemple                | Par défaut | Notes |
| :-----------------------: | :------: | :--------------------------------------------------------------: | :----------------------------------: | :--------: | :---: |
|     `user.createdAt`      |  `Date`  |                Date de création de l'utilisateur                 |       2022-03-21T16:44:40.000Z       |            |       |
| `user.default_event_mail` | `string` | Adresse mail par défaut utilisé lors de la création d'évènements |            test@gmail.com            |   `null`   |       |
|         `user.id`         | `string` |                      UUID de l'utilisateur                       | 339768db-a936-11ec-baf8-0242ac160002 |            |       |
|     `user.updatedAt`      |  `Date`  |        Date de la dernière modification de l'utilisateur         |       2022-03-21T16:44:40.000Z       |            |       |
|      `user.username`      | `string` |                       Nom de l'utilisateur                       |              JeanMarc73              |            |       |
|    `profile_image_url`    | `string` |                    URL de l'image de profile                     |        www.test.com/image.png        |            |       |

**Exemple**

```json
{
  "createdAt": "2022-03-21T16:44:40.000Z",
  "default_event_mail": null,
  "id": "339768db-a936-11ec-baf8-0242ac160002",
  "updatedAt": "2022-03-22T12:49:25.000Z",
  "username": "michel43"
}
```

### `DELETE`

`Authentification Utilisateur concerné ou Administrateur requise`

**Description**

Supprime l'utilisateur correspondant au paramètre `id` (soft-delete)

**Paramètres**

|      Clé      |   Type    |                    Description                    |      Exemple       |
| :-----------: | :-------: | :-----------------------------------------------: | :----------------: |
| `forceDelete` | `boolean` | Supprime définitivement l'utilisateur (dangereux) | `forceDelete=true` |

### `PATCH`

`Authentification Utilisateur concerné ou Administrateur requise`

**Description**

Met à jour les informations de l'utilisateur correspondant au paramètre `id`

**Données du Body**

|         Clé         |   Type   |        Description        |        Exemple         | Par défaut | Notes |
| :-----------------: | :------: | :-----------------------: | :--------------------: | :--------: | :---: |
|       `login`       | `string` |    Login de connexion     |        bernar52        |            |       |
|     `password`      | `string` |       Mot de passe        |     Incroyablemdp      |            |       |
|     `username`      | `string` |  Latitude de l'évènement  |      Jean Bernard      |            |       |
|   `default_mail`    | `string` | Longitude de l'évènement  |     test@gamil.com     |            |       |
| `profile_image_url` | `string` | URL de l'image de profile | www.test.com/image.png |            |       |

```json
{
  "login": "bernard52",
  "password": "Incroyablemdp",
  "username": "Jean Bernard",
  "default_mail": "test@gamil.com"
}
```

## /:id/account

*Chemin complet: `/api/user/:id/account`*

### `GET`

`Authentification Utilisateur concerné ou Administrateur requise`

**Description**

Retourne le compte correspondant au paramètre `id` 

**Données retournées**

|      Clé       |  Type   |                Description                 | Exemple | Par défaut | Notes |
| :------------: | :-----: | :----------------------------------------: | :-----: | :--------: | :---: |
|   createdAt    |  Date   |         Date de création du compte         |         |            |       |
|       id       | string  |               UUID du compte               |         |            |       |
|   updatedAt    |  Date   | Date de la dernière modification du compte |         |            |       |
|     login      | string  |              Login du compte               |         |            |       |
|    isAdmin     | boolean | Indique si le compte est un administrateur |         |            |       |
| last_connexion |  Date   |  Date de la dernière connexion du compte   |         |            |       |

**Exemple**

```json
{
  "createdAt": "2022-03-28T11:17:52.000Z",
  "id": "8524fa9d-ab7e-11ec-b27d-0242ac160004",
  "isAdmin": false,
  "last_connexion": "2022-03-28T11:20:22.000Z",
  "login": "gerardparmas",
  "updatedAt": "2022-03-28T11:17:52.000Z"
}
```

## /:id/restore

*Chemin complet: `/api/user/:id/restore`*

### `POST`

`Authentification Utilisateur concerné ou Administrateur requise`

**Description**

Restaure l'utilisateur correspondant au paramètre `id` s'il a été solf-delete

## /:id/self-event

*Chemin complet: `/api/user/:id/self-event`*

### `GET`

`Authentification Utilisateur concerné ou Administrateur requise`

**Description**

Retourne tous les évènements où l'utilisateur correspondant au paramètre `id` est propriétaire

**Paramètres**

|      Clé       |   Type    |                             Description                              |       Exemple       |
| :------------: | :-------: | :------------------------------------------------------------------: | :-----------------: |
| `participants` | `boolean` | Retourne la liste des participants avec les données des utilisateurs | `participants=true` |

 Données retournées

Liste de tous les évènements correspondants

|               Clé               |    Type    |                        Description                        |               Exemple                | Par défaut |        Notes         |
| :-----------------------------: | :--------: | :-------------------------------------------------------: | :----------------------------------: | :--------: | :------------------: |
|             `count`             |  `number`  |                    Nombre d'évènement                     |                  0                   |            |                      |
|            `events`             | `object[]` |  Liste des évènements où l'utilisateur est propriétaire   |                                      |            |                      |
|         `event.coords`          |  `object`  |                Coordonnées de l'évènement                 |                                      |            |                      |
|        `coords.address`         |  `string`  |             Adresse textuelle de l'évènement              |  3 Rue des Bégonias, Nancy, France   |            |                      |
|          `coords.lat`           |  `number`  |                  Latitude de l'évènement                  |              48.688426               |            |                      |
|          `coords.long`          |  `number`  |                 Longitude de l'évènement                  |               6.168987               |            |                      |
|        `event.createdAt`        |   `Date`   |              Date de création de l'évènement              |       2022-03-21T16:44:40.000Z       |            |                      |
|          `event.date`           |   `Date`   |                     Date l'évènement                      |       2022-03-21T16:44:40.000Z       |            |                      |
|       `event.description`       |  `string`  |                Description de l'évènement                 |           Incroyable fête            |   `null`   |                      |
|          `event.mail`           |  `string`  |          Adresse mail de contact de l'évènement           |             test@test.fr             |   `null`   |                      |
|        `event.owner_id`         |  `string`  |      Id de l'utilisateur propriétaire de l'évènement      | 339768db-a936-11ec-baf8-0242ac160002 |   `null`   |                      |
|          `event.title`          |  `string`  |                   Titre de l'évènement                    |           Incroyable fête            |            |                      |
|        `event.updatedAt`        |   `Date`   |       Date la dernière modification de l'évènement        |       2022-03-21T16:44:40.000Z       |            |                      |
|    `event.comingParticipant`    |  `number`  |      Nombre de participants ayant validé leur venue       |                  10                  |            | `?participants=true` |
|    `event.totalParticipant`     |  `number`  |               Nombre total de participants                |                  20                  |            | `?participants=true` |
|      `event.participants`       | `object[]` |           Liste des participants de l'évènement           |                                      |            | `?participants=true` |
|    `participant.comeToEvent`    | `boolean`  |       Présence ou non du participant à l'évènement        |                 true                 |            | `?participants=true` |
|     `participant.createdAt`     |   `Date`   |         Date de création du compte du participant         |       2022-03-21T16:44:40.000Z       |            | `?participants=true` |
|        `participant.id`         |  `string`  |                    UUID du participant                    | 339768db-a936-11ec-baf8-0242ac160002 |            | `?participants=true` |
|     `participant.updatedAt`     |   `Date`   | Date de la dernière modification du compte du participant |       2022-03-21T16:44:40.000Z       |            | `?participants=true` |
|     `participant.username`      |  `string`  |             Nom d'utilisateur du participant              |              Jean Marc               |            | `?participants=true` |
| `participant.profile_image_url` |  `string`  |                 URL de l'image de profile                 |        www.test.com/image.png        |            | `?participants=true` |

**Exemple**

```json
{
  "count": 2,
  "events": [
    {
      "coords": {
        "address": "3 Rue des Bégonias, Nancy, France",
        "lat": 48.688426,
        "long": 6.168987
      },
      "createdAt": "2022-03-21T16:50:19.000Z",
      "date": "2022-04-04T10:00:00.000Z",
      "description": "...",
      "id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
      "mail": null,
      "owner_id": "73b745ae-8d7c-4e38-8109-5a3bf81b99e7",
      "title": "Incroyable fête",
      "updatedAt": "2022-03-23T13:37:03.000Z",
      "participants": [
        {
          "comeToEvent": true,
          "createdAt": "2022-03-21T16:44:40.000Z",
          "id": "339768db-a936-11ec-baf8-0242ac160002",
          "updatedAt": "2022-03-24T08:21:36.000Z",
          "username": "michel43"
        }
      ],
      "comingParticipant": 1,
      "totalParticipant": 1
    }
  ]
}
```

## /:id/joined-event

*Chemin complet: `/api/user/:id/joined-event`*

### `GET`

`Authentification Utilisateur concerné ou Administrateur requise`

**Description**

Retourne tous les évènements auxquels participe l'utilisateur correspondant au paramètre `id`

**Paramètres**

|      Clé       |   Type    |                             Description                              |       Exemple       |
| :------------: | :-------: | :------------------------------------------------------------------: | :-----------------: |
| `participants` | `boolean` | Retourne la liste des participants avec les données des utilisateurs | `participants=true` |
|  `embedOwner`  | `boolean` |         Retourne les données du propriétaire de l'évènement          |  `embedOwner=true`  |

 Données retournées

Liste de tous les évènements correspondants

|               Clé               |    Type    |                        Description                         |               Exemple                | Par défaut |        Notes         |
| :-----------------------------: | :--------: | :--------------------------------------------------------: | :----------------------------------: | :--------: | :------------------: |
|             `count`             |  `number`  |                     Nombre d'évènement                     |                  0                   |            |                      |
|            `events`             | `object[]` |   Liste des évènements où l'utilisateur est propriétaire   |                                      |            |                      |
|       `event.comeToEvent`       | `boolean`  |       Présence ou non de l'utilisateur à l'évènement       |                 true                 |            |                      |
|         `event.coords`          |  `object`  |                 Coordonnées de l'évènement                 |                                      |            |                      |
|        `coords.address`         |  `string`  |              Adresse textuelle de l'évènement              |  3 Rue des Bégonias, Nancy, France   |            |                      |
|          `coords.lat`           |  `number`  |                  Latitude de l'évènement                   |              48.688426               |            |                      |
|          `coords.long`          |  `number`  |                  Longitude de l'évènement                  |               6.168987               |            |                      |
|        `event.createdAt`        |   `Date`   |              Date de création de l'évènement               |       2022-03-21T16:44:40.000Z       |            |                      |
|          `event.date`           |   `Date`   |                      Date l'évènement                      |       2022-03-21T16:44:40.000Z       |            |                      |
|       `event.description`       |  `string`  |                 Description de l'évènement                 |           Incroyable fête            |   `null`   |                      |
|          `event.mail`           |  `string`  |           Adresse mail de contact de l'évènement           |             test@test.fr             |   `null`   |                      |
|        `event.owner_id`         |  `string`  |      Id de l'utilisateur propriétaire de l'évènement       | 339768db-a936-11ec-baf8-0242ac160002 |   `null`   |                      |
|          `event.title`          |  `string`  |                    Titre de l'évènement                    |           Incroyable fête            |            |                      |
|        `event.updatedAt`        |   `Date`   |        Date la dernière modification de l'évènement        |       2022-03-21T16:44:40.000Z       |            |                      |
|    `event.comingParticipant`    |  `number`  |       Nombre de participants ayant validé leur venue       |                  10                  |            | `?participants=true` |
|    `event.totalParticipant`     |  `number`  |                Nombre total de participants                |                  20                  |            | `?participants=true` |
|      `event.participants`       | `object[]` |           Liste des participants de l'évènement            |                                      |            | `?participants=true` |
|    `participant.comeToEvent`    | `boolean`  |        Présence ou non du participant à l'évènement        |                 true                 |            | `?participants=true` |
|     `participant.createdAt`     |   `Date`   |         Date de création du compte du participant          |       2022-03-21T16:44:40.000Z       |            | `?participants=true` |
|        `participant.id`         |  `string`  |                    UUID du participant                     | 339768db-a936-11ec-baf8-0242ac160002 |            | `?participants=true` |
|     `participant.updatedAt`     |   `Date`   | Date de la dernière modification du compte du participant  |       2022-03-21T16:44:40.000Z       |            | `?participants=true` |
|     `participant.username`      |  `string`  |              Nom d'utilisateur du participant              |              Jean Marc               |            | `?participants=true` |
| `participant.profile_image_url` |  `string`  |                 URL de l'image de profile                  |        www.test.com/image.png        |            | `?participants=true` |
|             `owner`             |  `object`  |                Propriétaire de l'évènement                 |                                      |   `null`   |  `?embedOwner=true`  |
|        `owner.createdAt`        |   `Date`   |              Date de création du propriétaire              |       2022-03-21T16:44:40.000Z       |            |  `?embedOwner=true`  |
|           `owner.id`            |  `string`  |                    UUID du propriétaire                    | 339768db-a936-11ec-baf8-0242ac160002 |            |  `?embedOwner=true`  |
|        `owner.updatedAt`        |   `Date`   | Date de la dernière modification du compte du propriétaire |       2022-03-21T16:44:40.000Z       |            |  `?embedOwner=true`  |
|        `owner.username`         |  `string`  |            Nom de l'utilisateur du propriétaire            |              JeanMarc73              |            |  `?embedOwner=true`  |
|    `owner.profile_image_url`    |  `string`  |                 URL de l'image de profile                  |        www.test.com/image.png        |            |  `?embedOwner=true`  |

**Exemple**

```json
{
  "count": 1,
  "events": [
    {
      "comeToEvent": true,
      "coords": {
        "address": "3 Rue des Bégonias, Nancy, France",
        "lat": 48.688426,
        "long": 6.168987
      },
      "createdAt": "2022-03-21T16:50:19.000Z",
      "date": "2022-04-04T10:00:00.000Z",
      "description": "...",
      "id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
      "mail": null,
      "owner_id": "73b745ae-8d7c-4e38-8109-5a3bf81b99e7",
      "title": "Incroyable fête",
      "updatedAt": "2022-03-23T13:37:03.000Z",
      "participants": [
        {
          "comeToEvent": true,
          "createdAt": "2022-03-21T16:44:40.000Z",
          "id": "339768db-a936-11ec-baf8-0242ac160002",
          "updatedAt": "2022-03-24T08:21:36.000Z",
          "username": "michel43"
        }
      ],
      "comingParticipant": 1,
      "totalParticipant": 1,
      "owner": {
        "createdAt": "2022-03-23T13:06:56.000Z",
        "id": "73b745ae-8d7c-4e38-8109-5a3bf81b99e7",
        "updatedAt": "2022-03-23T16:19:25.000Z",
        "username": "geoffrey1u"
      }
    }
  ]
}
```
