# Comment Endpoint

*Racine: `/api/comment`*

## /

### `GET`

`Authentification Administrateur requise`

**Description**

Retourne tous les commmentaires

**Paramètres**

|      Clé       |   Type    |                                        Description                                         |       Exemple       |
| :------------: | :-------: | :----------------------------------------------------------------------------------------: | :-----------------: |
| `embedAuthor`  | `boolean` |                      Retourne les données de l'auteur du commentaire                       | `embedAuthor=true`  |
|  `embedEvent`  | `boolean` |                     Retourne les données du commentaire de l'évènement                     |  `embedEvent=true`  |
|  `embedOwner`  | `boolean` |         Retourne les données du propriétaire de l'évènement (requière embedEvent)          |  `embedOwner=true`  |
| `participants` | `boolean` | Retourne la liste des participants avec les données des utilisateurs (requière embedEvent) | `participants=true` |

**Données retournées**

|            Clé            |    Type    |                        Description                         |               Exemple                | Par défaut |                Notes                 |
| :-----------------------: | :--------: | :--------------------------------------------------------: | :----------------------------------: | :--------: | :----------------------------------: |
|          `count`          |  `number`  |                   Nombre de commentaire                    |                  0                   |            |                                      |
|        `comments`         | `object[]` |                   Liste des commentaires                   |                                      |            |                                      |
|    `comment.author_id`    |  `string`  |              UUID de l'auteur du commentaire               | 339768db-a936-11ec-baf8-0242ac160002 |            |                                      |
|    `comment.createdAt`    |   `Date`   |              Date de création du commentaire               |       2022-03-21T16:59:58.000Z       |            |                                      |
|    `comment.event_id`     |  `string`  |           UUID de de l'évènement du commentaire            | 339768db-a936-11ec-baf8-0242ac160002 |            |                                      |
|       `comment.id`        |  `string`  |                    UUID du commentaire                     | 339768db-a936-11ec-baf8-0242ac160002 |            |                                      |
|     `comment.message`     |  `string`  |                   Message du commentaire                   |            wow incroyable            |            |                                      |
|    `comment.updatedAt`    |   `Date`   |            Date de modification du commentaire             |       2022-03-21T16:59:58.000Z       |            |                                      |
|     `comment.author`      |  `object`  |                   Auteur du commentaire                    |                                      |            |         `?embedAuthor=true`          |
|    `author.createdAt`     |   `Date`   |           Date de création du compte de l'auteur           |       2022-03-21T16:44:40.000Z       |            |         `?embedAuthor=true`          |
|        `author.id`        |  `string`  |                      UUID de l'auteur                      | 339768db-a936-11ec-baf8-0242ac160002 |            |         `?embedAuthor=true`          |
|    `author.updatedAt`     |   `Date`   |   Date de la dernière modification du compte de l'auteur   |       2022-03-21T16:44:40.000Z       |            |         `?embedAuthor=true`          |
|     `author.username`     |  `string`  |              Nom de l'utilisateur de l'auteur              |              JeanMarc73              |            |         `?embedAuthor=true`          |
|      `comment.event`      |  `object`  |                  Évènement du commentaire                  |                                      |            |          `?embedEvent=true`          |
|      `event.coords`       |  `object`  |                 Coordonnées de l'évènement                 |                                      |            |          `?embedEvent=true`          |
|     `coords.address`      |  `string`  |              Adresse textuelle de l'évènement              |  3 Rue des Bégonias, Nancy, France   |            |          `?embedEvent=true`          |
|       `coords.lat`        |  `number`  |                  Latitude de l'évènement                   |              48.688426               |            |          `?embedEvent=true`          |
|       `coords.long`       |  `number`  |                  Longitude de l'évènement                  |               6.168987               |            |          `?embedEvent=true`          |
|     `event.createdAt`     |   `Date`   |              Date de création de l'évènement               |       2022-03-21T16:44:40.000Z       |            |          `?embedEvent=true`          |
|       `event.date`        |   `Date`   |                      Date l'évènement                      |       2022-03-21T16:44:40.000Z       |            |          `?embedEvent=true`          |
|    `event.description`    |  `string`  |                 Description de l'évènement                 |           Incroyable fête            |   `null`   |          `?embedEvent=true`          |
|       `event.mail`        |  `string`  |           Adresse mail de contact de l'évènement           |             test@test.fr             |   `null`   |          `?embedEvent=true`          |
|     `event.owner_id`      |  `string`  |      Id de l'utilisateur propriétaire de l'évènement       | 339768db-a936-11ec-baf8-0242ac160002 |   `null`   |          `?embedEvent=true`          |
|       `event.owner`       |  `object`  |                Propriétaire de l'évènement                 |                                      |   `null`   |  `?embedEvent=true&embedOwner=true`  |
|     `owner.createdAt`     |   `Date`   |              Date de création du propriétaire              |       2022-03-21T16:44:40.000Z       |            |  `?embedEvent=true&embedOwner=true`  |
|        `owner.id`         |  `string`  |                    UUID du propriétaire                    | 339768db-a936-11ec-baf8-0242ac160002 |            |  `?embedEvent=true&embedOwner=true`  |
|     `owner.updatedAt`     |   `Date`   | Date de la dernière modification du compte du propriétaire |       2022-03-21T16:44:40.000Z       |            |  `?embedEvent=true&embedOwner=true`  |
|     `owner.username`      |  `string`  |            Nom de l'utilisateur du propriétaire            |              JeanMarc73              |            |  `?embedEvent=true&embedOwner=true`  |
|       `event.title`       |  `string`  |                    Titre de l'évènement                    |           Incroyable fête            |            |          `?embedEvent=true`          |
|     `event.updatedAt`     |   `Date`   |        Date la dernière modification de l'évènement        |       2022-03-21T16:44:40.000Z       |            |          `?embedEvent=true`          |
| `event.comingParticipant` |  `number`  |       Nombre de participants ayant validé leur venue       |                  10                  |            | `?embedEvent=true&participants=true` |
| `event.totalParticipant`  |  `number`  |                Nombre total de participants                |                  20                  |            | `?embedEvent=true&participants=true` |
|   `event.participants`    | `object[]` |           Liste des participants de l'évènement            |                                      |            | `?embedEvent=true&participants=true` |
| `participant.comeToEvent` | `boolean`  |        Présence ou non du participant à l'évènement        |                 true                 |            | `?embedEvent=true&participants=true` |
|  `participant.createdAt`  |   `Date`   |         Date de création du compte du participant          |       2022-03-21T16:44:40.000Z       |            | `?embedEvent=true&participants=true` |
|     `participant.id`      |  `string`  |                    UUID du participant                     | 339768db-a936-11ec-baf8-0242ac160002 |            | `?embedEvent=true&participants=true` |
|  `participant.updatedAt`  |   `Date`   | Date de la dernière modification du compte du participant  |       2022-03-21T16:44:40.000Z       |            | `?embedEvent=true&participants=true` |
|  `participant.username`   |  `string`  |              Nom d'utilisateur du participant              |              Jean Marc               |            | `?embedEvent=true&participants=true` |

**Exemple**

```json
{
  "comments": [
    {
      "author_id": "339768db-a936-11ec-baf8-0242ac160002",
      "createdAt": "2022-03-21T16:59:58.000Z",
      "event_id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
      "id": "56f40716-a938-11ec-baf8-0242ac160002",
      "message": "...",
      "updatedAt": "2022-03-29T11:32:37.000Z",
      "author": {
        "createdAt": "2022-03-21T16:44:40.000Z",
        "id": "339768db-a936-11ec-baf8-0242ac160002",
        "updatedAt": "2022-03-25T09:09:19.000Z",
        "username": "michel43"
      },
      "event": {
        "coords": {
          "address": "3 Rue des Bégonias, Nancy, France",
          "lat": 48.688426,
          "long": 6.168987
        },
        "createdAt": "2022-03-21T16:50:19.000Z",
        "date": "2022-04-25T08:30:00.000Z",
        "description": "...",
        "id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
        "mail": "user@gmail.com",
        "owner_id": "e024493c-04af-40b8-98da-f3731e020073",
        "title": "Incroyable fête",
        "updatedAt": "2022-03-29T11:32:19.000Z",
        "participants": [
          {
            "comeToEvent": true,
            "createdAt": "2022-03-28T16:01:48.000Z",
            "id": "e024493c-04af-40b8-98da-f3731e020073",
            "updatedAt": "2022-03-28T16:01:48.000Z",
            "username": "user"
          },
          {
            "comeToEvent": false,
            "createdAt": "2022-03-28T11:37:39.000Z",
            "id": "477294b7-fd5f-432a-9835-906bfa70f043",
            "updatedAt": "2022-03-28T11:37:39.000Z",
            "username": "sxdfgbhjk,l;:m"
          }
        ],
        "comingParticipant": 1,
        "totalParticipant": 2
      }
    },
    {
      "author_id": "8642b390-d7a3-43d6-928d-17c2ec3ee192",
      "createdAt": "2022-03-28T15:41:21.000Z",
      "event_id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
      "id": "007f2065-87cb-4ff2-8499-391a67683f29",
      "message": "this is a test",
      "updatedAt": "2022-03-28T15:41:21.000Z",
      "author": {
        "createdAt": "2022-03-28T12:45:45.000Z",
        "id": "8642b390-d7a3-43d6-928d-17c2ec3ee192",
        "updatedAt": "2022-03-28T12:45:45.000Z",
        "username": "tania"
      },
      "event": {
        "coords": {
          "address": "3 Rue des Bégonias, Nancy, France",
          "lat": 48.688426,
          "long": 6.168987
        },
        "createdAt": "2022-03-21T16:50:19.000Z",
        "date": "2022-04-25T08:30:00.000Z",
        "description": "...",
        "id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
        "mail": "user@gmail.com",
        "owner_id": "e024493c-04af-40b8-98da-f3731e020073",
        "title": "Incroyable fête",
        "updatedAt": "2022-03-29T11:32:19.000Z",
        "participants": [
          {
            "comeToEvent": true,
            "createdAt": "2022-03-28T16:01:48.000Z",
            "id": "e024493c-04af-40b8-98da-f3731e020073",
            "updatedAt": "2022-03-28T16:01:48.000Z",
            "username": "user"
          },
          {
            "comeToEvent": false,
            "createdAt": "2022-03-28T11:37:39.000Z",
            "id": "477294b7-fd5f-432a-9835-906bfa70f043",
            "updatedAt": "2022-03-28T11:37:39.000Z",
            "username": "sxdfgbhjk,l;:m"
          }
        ],
        "comingParticipant": 1,
        "totalParticipant": 2
      }
    }
  ],
  "count": 2
}
```

## /:id

### `GET`

**Description**

Retourne le commentaire correspondant à l'identifiant `id`.

**Paramètres**

|      Clé       |   Type    |                                        Description                                         |       Exemple       |
| :------------: | :-------: | :----------------------------------------------------------------------------------------: | :-----------------: |
| `embedAuthor`  | `boolean` |                      Retourne les données de l'auteur du commentaire                       | `embedAuthor=true`  |
|  `embedEvent`  | `boolean` |                     Retourne les données du commentaire de l'évènement                     |  `embedEvent=true`  |
|  `embedOwner`  | `boolean` |         Retourne les données du propriétaire de l'évènement (requière embedEvent)          |  `embedOwner=true`  |
| `participants` | `boolean` | Retourne la liste des participants avec les données des utilisateurs (requière embedEvent) | `participants=true` |

**Données retournées**

|            Clé            |    Type    |                        Description                         |               Exemple                | Par défaut |                Notes                 |
| :-----------------------: | :--------: | :--------------------------------------------------------: | :----------------------------------: | :--------: | :----------------------------------: |
|        `author_id`        |  `string`  |              UUID de l'auteur du commentaire               | 339768db-a936-11ec-baf8-0242ac160002 |            |                                      |
|        `createdAt`        |   `Date`   |              Date de création du commentaire               |       2022-03-21T16:59:58.000Z       |            |                                      |
|        `event_id`         |  `string`  |           UUID de de l'évènement du commentaire            | 339768db-a936-11ec-baf8-0242ac160002 |            |                                      |
|           `id`            |  `string`  |                    UUID du commentaire                     | 339768db-a936-11ec-baf8-0242ac160002 |            |                                      |
|         `message`         |  `string`  |                   Message du commentaire                   |            wow incroyable            |            |                                      |
|        `updatedAt`        |   `Date`   |            Date de modification du commentaire             |       2022-03-21T16:59:58.000Z       |            |                                      |
|         `author`          |  `object`  |                   Auteur du commentaire                    |                                      |            |         `?embedAuthor=true`          |
|    `author.createdAt`     |   `Date`   |           Date de création du compte de l'auteur           |       2022-03-21T16:44:40.000Z       |            |         `?embedAuthor=true`          |
|        `author.id`        |  `string`  |                      UUID de l'auteur                      | 339768db-a936-11ec-baf8-0242ac160002 |            |         `?embedAuthor=true`          |
|    `author.updatedAt`     |   `Date`   |   Date de la dernière modification du compte de l'auteur   |       2022-03-21T16:44:40.000Z       |            |         `?embedAuthor=true`          |
|     `author.username`     |  `string`  |              Nom de l'utilisateur de l'auteur              |              JeanMarc73              |            |         `?embedAuthor=true`          |
|          `event`          |  `object`  |                  Évènement du commentaire                  |                                      |            |          `?embedEvent=true`          |
|      `event.coords`       |  `object`  |                 Coordonnées de l'évènement                 |                                      |            |          `?embedEvent=true`          |
|     `coords.address`      |  `string`  |              Adresse textuelle de l'évènement              |  3 Rue des Bégonias, Nancy, France   |            |          `?embedEvent=true`          |
|       `coords.lat`        |  `number`  |                  Latitude de l'évènement                   |              48.688426               |            |          `?embedEvent=true`          |
|       `coords.long`       |  `number`  |                  Longitude de l'évènement                  |               6.168987               |            |          `?embedEvent=true`          |
|     `event.createdAt`     |   `Date`   |              Date de création de l'évènement               |       2022-03-21T16:44:40.000Z       |            |          `?embedEvent=true`          |
|       `event.date`        |   `Date`   |                      Date l'évènement                      |       2022-03-21T16:44:40.000Z       |            |          `?embedEvent=true`          |
|    `event.description`    |  `string`  |                 Description de l'évènement                 |           Incroyable fête            |   `null`   |          `?embedEvent=true`          |
|       `event.mail`        |  `string`  |           Adresse mail de contact de l'évènement           |             test@test.fr             |   `null`   |          `?embedEvent=true`          |
|     `event.owner_id`      |  `string`  |      Id de l'utilisateur propriétaire de l'évènement       | 339768db-a936-11ec-baf8-0242ac160002 |   `null`   |          `?embedEvent=true`          |
|       `event.owner`       |  `object`  |                Propriétaire de l'évènement                 |                                      |   `null`   |  `?embedEvent=true&embedOwner=true`  |
|     `owner.createdAt`     |   `Date`   |              Date de création du propriétaire              |       2022-03-21T16:44:40.000Z       |            |  `?embedEvent=true&embedOwner=true`  |
|        `owner.id`         |  `string`  |                    UUID du propriétaire                    | 339768db-a936-11ec-baf8-0242ac160002 |            |  `?embedEvent=true&embedOwner=true`  |
|     `owner.updatedAt`     |   `Date`   | Date de la dernière modification du compte du propriétaire |       2022-03-21T16:44:40.000Z       |            |  `?embedEvent=true&embedOwner=true`  |
|     `owner.username`      |  `string`  |            Nom de l'utilisateur du propriétaire            |              JeanMarc73              |            |  `?embedEvent=true&embedOwner=true`  |
|       `event.title`       |  `string`  |                    Titre de l'évènement                    |           Incroyable fête            |            |          `?embedEvent=true`          |
|     `event.updatedAt`     |   `Date`   |        Date la dernière modification de l'évènement        |       2022-03-21T16:44:40.000Z       |            |          `?embedEvent=true`          |
| `event.comingParticipant` |  `number`  |       Nombre de participants ayant validé leur venue       |                  10                  |            | `?embedEvent=true&participants=true` |
| `event.totalParticipant`  |  `number`  |                Nombre total de participants                |                  20                  |            | `?embedEvent=true&participants=true` |
|   `event.participants`    | `object[]` |           Liste des participants de l'évènement            |                                      |            | `?embedEvent=true&participants=true` |
| `participant.comeToEvent` | `boolean`  |        Présence ou non du participant à l'évènement        |                 true                 |            | `?embedEvent=true&participants=true` |
|  `participant.createdAt`  |   `Date`   |         Date de création du compte du participant          |       2022-03-21T16:44:40.000Z       |            | `?embedEvent=true&participants=true` |
|     `participant.id`      |  `string`  |                    UUID du participant                     | 339768db-a936-11ec-baf8-0242ac160002 |            | `?embedEvent=true&participants=true` |
|  `participant.updatedAt`  |   `Date`   | Date de la dernière modification du compte du participant  |       2022-03-21T16:44:40.000Z       |            | `?embedEvent=true&participants=true` |
|  `participant.username`   |  `string`  |              Nom d'utilisateur du participant              |              Jean Marc               |            | `?embedEvent=true&participants=true` |

**Exemple**

```json
{
  "author_id": "339768db-a936-11ec-baf8-0242ac160002",
  "createdAt": "2022-03-21T16:59:58.000Z",
  "event_id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
  "id": "56f40716-a938-11ec-baf8-0242ac160002",
  "message": "...",
  "updatedAt": "2022-03-22T09:16:52.000Z",
  "author": {
    "createdAt": "2022-03-21T16:44:40.000Z",
    "id": "339768db-a936-11ec-baf8-0242ac160002",
    "updatedAt": "2022-03-25T09:09:19.000Z",
    "username": "michel43"
  },
  "event": {
    "coords": {
      "address": "3 Rue des Bégonias, Nancy, France",
      "lat": 48.688426,
      "long": 6.168987
    },
    "createdAt": "2022-03-21T16:50:19.000Z",
    "date": null,
    "description": "...",
    "id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
    "mail": null,
    "owner_id": "339768db-a936-11ec-baf8-0242ac160002",
    "title": "Incroyable fête",
    "updatedAt": "2022-03-21T16:50:19.000Z",
    "owner": {
      "createdAt": "2022-03-21T16:44:40.000Z",
      "id": "339768db-a936-11ec-baf8-0242ac160002",
      "updatedAt": "2022-03-25T09:09:19.000Z",
      "username": "michel43"
    },
    "participants": [
      {
        "comeToEvent": true,
        "createdAt": "2022-03-21T16:44:40.000Z",
        "id": "339768db-a936-11ec-baf8-0242ac160002",
        "updatedAt": "2022-03-25T09:09:19.000Z",
        "username": "michel43"
      }
    ],
    "comingParticipant": 1,
    "totalParticipant": 1
  }
}
```

### `DELETE`

**Description**

Supprime le commentaire correspondant au paramètre `id` (soft-delete)

**Paramètres**

|      Clé      |   Type    |                    Description                    |      Exemple       |
| :-----------: | :-------: | :-----------------------------------------------: | :----------------: |
| `forceDelete` | `boolean` | Supprime définitivement le commentaire (dangereux) | `forceDelete=true` |