# User Endpoint

*Racine: `/api/user`*

## /

*Chemin complet: `/api/user`*

### `GET`

**Description**

Retourne tous les utilisateurs

**Données retournées**

|            Clé            |   Type   |                           Description                            |               Exemple                | Par défaut | Notes |
| :-----------------------: | :------: | :--------------------------------------------------------------: | :----------------------------------: | :--------: | :---: |
|          `count`          | `number` |                      Nombre d'utilisateurs                       |                  0                   |            |       |
|          `users`          | `user[]` |                           Utilisateurs                           |                                      |            |       |
|     `user.createdAt`      |  `Date`  |                Date de création de l'utilisateur                 |       2022-03-21T16:44:40.000Z       |            |       |
| `user.default_event_mail` | `string` | Adresse mail par défaut utilisé lors de la création d'évènements |            test@gmail.com            |   `null`   |       |
|         `user.id`         | `string` |                      UUID de l'utilisateur                       | 339768db-a936-11ec-baf8-0242ac160002 |            |       |
|   `user.last_connexion`   |  `Date`  |          Date de la dernière connexion de l'utilisateur          |       2022-03-21T16:44:40.000Z       |            |       |
|     `user.updatedAt`      |  `Date`  |        Date de la dernière modification de l'utilisateur         |       2022-03-21T16:44:40.000Z       |            |       |
|      `user.username`      | `string` |                       Nom de l'utilisateur                       |              JeanMarc73              |            |       |


**Exemple**

```json
{
  "count": 1,
  "users": [
    {
      "createdAt": "2022-03-21T16:44:40.000Z",
      "default_event_mail": null,
      "id": "339768db-a936-11ec-baf8-0242ac160002",
      "last_connexion": "2022-03-21T16:44:40.000Z",
      "updatedAt": "2022-03-22T12:49:25.000Z",
      "username": "michel43"
    }
  ]
}
```

### `POST`

**Description**

Créé un nouvel utilisateur

**Body Request**

|      Clé       |   Type   |                           Description                            |    Exemple     | Par défaut |  Notes   |
| :------------: | :------: | :--------------------------------------------------------------: | :------------: | :--------: | :------: |
|   `username`   | `string` |                        Nom d'utilisateur                         |   JeanMarc73   |            | `Requis` |
|   `password`   | `string` |                    Mot de passe (non-crypté)                     | incroyablemdp  |            | `Requis` |
| `default_mail` | `string` | Adresse mail par défaut utilisé lors de la création d'évènements | test@gmail.com |   `null`   |          |

**Request Body Example**

  ```json
  {
    "default_email": "test@test.fr",
    "password": "incroyablemdp",
    "username": "jean-marc",
  }
  ```

**Response Data**

Nouvel utilisateur créé

## /:id

*Chemin complet: `/api/user/:id`*

### `GET`

**Description**

Retourne l'utilisateur correspondant au paramètre `id`

**Données retournées**

Utilisateur correspondant

**Exemple**

```json
{
  "createdAt": "2022-03-21T16:44:40.000Z",
  "default_event_mail": null,
  "id": "339768db-a936-11ec-baf8-0242ac160002",
  "last_connexion": "2022-03-21T16:44:40.000Z",
  "updatedAt": "2022-03-22T12:49:25.000Z",
  "username": "michel43"
}
```

### `DELETE`

**Description**

Supprime l'utilisateur correspondant au paramètre `id` (soft-delete)

## /:id/restore

### `POST`

**Description**

Restaure l'utilisateur correspondant au paramètre `id` s'il a été solf-delete

## /:id/self-event

### `GET`

**Description**

Retourne tous les évènements où l'utilisateur correspondant au paramètre `id` est propriétaire

**Paramètres**

| Clé          | Type    | Description                                                          | Exemple           |
| ------------ | ------- | -------------------------------------------------------------------- | ----------------- |
| participants | boolean | Retourne la liste des participants avec les données des utilisateurs | participants=true |
| embedOwner   | boolean | Retourne les données du propriétaire de l'évènement                  | embedOwner=true   |

 Données retournées

Liste de tous les évènements correspondants

 Exemple

```json
{
  "count": 1,
  "events": [
    {
      "coords": {
        "address": "3 Rue des Bégonias, Nancy, France",
        "lat": 48.688426,
        "long": 6.168987
      },
      "createdAt": "2022-03-21T16:50:19.000Z",
      "date": "2022-03-23T12:55:49.000Z",
      "description": "...",
      "id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
      "mail": "test@test.com",
      "owner_id": "339768db-a936-11ec-baf8-0242ac160002",
      "title": "Incroyable fête",
      "updatedAt": "2022-03-23T12:55:49.000Z"
    }
  ]
}
```

`participants=true`

```json
{
  "count": 1,
  "events": [
    {
      "coords": {
        "address": "3 Rue des Bégonias, Nancy, France",
        "lat": 48.688426,
        "long": 6.168987
      },
      "createdAt": "2022-03-21T16:50:19.000Z",
      "date": "2022-03-23T12:55:49.000Z",
      "description": "...",
      "id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
      "mail": "test@test.com",
      "owner_id": "339768db-a936-11ec-baf8-0242ac160002",
      "title": "Incroyable fête",
      "updatedAt": "2022-03-23T12:55:49.000Z",
      "participants": [
        {
          "comeToEvent": false,
          "createdAt": "2022-03-21T16:44:40.000Z",
          "id": "339768db-a936-11ec-baf8-0242ac160002",
          "updatedAt": "2022-03-23T14:13:04.000Z",
          "username": "michel43"
        }
      ],
      "comingParticipant": 0,
      "totalParticipant": 0
    }
  ]
}
```

`embedOwner=true`

```json
{
  "count": 1,
  "events": [
    {
      "comeToEvent": false,
      "coords": {
        "address": "3 Rue des Bégonias, Nancy, France",
        "lat": 48.688426,
        "long": 6.168987
      },
      "createdAt": "2022-03-21T16:50:19.000Z",
      "date": "2022-03-23T12:55:49.000Z",
      "description": "desc",
      "id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
      "mail": "test@test.com",
      "owner_id": "339768db-a936-11ec-baf8-0242ac160002",
      "title": "Incroyable fête",
      "updatedAt": "2022-03-23T12:55:49.000Z",
      "owner": {
        "createdAt": "2022-03-21T16:44:40.000Z",
        "id": "339768db-a936-11ec-baf8-0242ac160002",
        "updatedAt": "2022-03-23T15:39:19.000Z",
        "username": "michel43"
      }
    }
  ]
}
```

## /:id/joined-event

### `GET`

**Description**

Retourne tous les évènements auxquels participe l'utilisateur correspondant au paramètre `id`

**Paramètres**

| Clé          | Type    | Description                                                          | Exemple           |
| ------------ | ------- | -------------------------------------------------------------------- | ----------------- |
| participants | boolean | Retourne la liste des participants avec les données des utilisateurs | participants=true |

 Données retournées

Liste de tous les évènements correspondants

 Exemple

```json
{
  "count": 1,
  "events": [
    {
      "comeToEvent": false,
      "coords": {
        "address": "3 Rue des Bégonias, Nancy, France",
        "lat": 48.688426,
        "long": 6.168987
      },
      "createdAt": "2022-03-21T16:50:19.000Z",
      "date": "2022-03-23T12:55:49.000Z",
      "description": "...",
      "id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
      "mail": "test@test.com",
      "owner_id": "339768db-a936-11ec-baf8-0242ac160002",
      "title": "Incroyable fête",
      "updatedAt": "2022-03-23T12:55:49.000Z"
    }
  ]
}
```

`participants=true`

```json
{
  "count": 1,
  "events": [
    {
      "comeToEvent": false,
      "coords": {
        "address": "3 Rue des Bégonias, Nancy, France",
        "lat": 48.688426,
        "long": 6.168987
      },
      "createdAt": "2022-03-21T16:50:19.000Z",
      "date": "2022-03-23T12:55:49.000Z",
      "description": "...",
      "id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
      "mail": "test@test.com",
      "owner_id": "339768db-a936-11ec-baf8-0242ac160002",
      "title": "Incroyable fête",
      "updatedAt": "2022-03-23T12:55:49.000Z",
      "participants": [
        {
          "comeToEvent": false,
          "createdAt": "2022-03-21T16:44:40.000Z",
          "id": "339768db-a936-11ec-baf8-0242ac160002",
          "updatedAt": "2022-03-23T14:13:04.000Z",
          "username": "michel43"
        }
      ],
      "comingParticipant": 0,
      "totalParticipant": 0
    }
  ]
}
```