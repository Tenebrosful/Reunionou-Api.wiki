# Event Endpoint

*Racine: `/api/event`*

## /

*Chemin complet: `/api/event`*

### `GET`

`Authentification Administrateur requise`

**Description**

Retourne tous les évènements

**Données retournées**

|               Clé               |    Type    |                        Description                         |               Exemple                | Par défaut |        Notes         |
| :-----------------------------: | :--------: | :--------------------------------------------------------: | :----------------------------------: | :--------: | :------------------: |
|             `count`             |  `number`  |                     Nombre d'évènement                     |                  0                   |            |                      |
|            `events`             | `object[]` |                    Liste des évènements                    |                                      |            |                      |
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
      "coords": {
        "address": "3 Rue des Bégonias, Nancy, France",
        "lat": 48.688426,
        "long": 6.168987
      },
      "createdAt": "2022-03-21T16:50:19.000Z",
      "date": "2022-03-31T08:30:00.000Z",
      "description": "...",
      "id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
      "mail": "user@gmail.com",
      "owner_id": "e024493c-04af-40b8-98da-f3731e020073",
      "title": "Incroyable fête",
      "updatedAt": "2022-03-29T11:33:24.000Z",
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
      "totalParticipant": 2,
      "owner": {
        "createdAt": "2022-03-28T16:01:48.000Z",
        "id": "e024493c-04af-40b8-98da-f3731e020073",
        "updatedAt": "2022-03-28T16:01:48.000Z",
        "username": "user"
      }
    }
  ]
}
```

### `POST`

`Authentification requise`

**Description**

Créé un nouvel évènement

**Données du Body**

|       Clé        |   Type   |           Description            |              Exemple              | Par défaut |                Notes                |
| :--------------: | :------: | :------------------------------: | :-------------------------------: | :--------: | :---------------------------------: |
|     `coords`     | `object` |    Coordonnées de l'évènement    |                                   |            |              `requis`               |
| `coords.address` | `string` | Adresse textuelle de l'évènement | 3 Rue des Bégonias, Nancy, France |            |              `requis`               |
|   `coords.lat`   | `number` |     Latitude de l'évènement      |             48.688426             |            |              `requis`               |
|  `coords.long`   | `number` |     Longitude de l'évènement     |             6.168987              |            |              `requis`               |
|      `date`      |  `Date`  |       Date de l'évènement        |     2022-03-21T16:44:40.000Z      |            |   `requis` Date future uniquement   |
|     `titre`      | `string` |       Titre de l'évènement       |           Party de ouf            |            |              `requis`               |
|  `description`   | `string` |    Description de l'évènement    |    Party de ouf incroyable wow    |   `null`   |                                     |
|      `mail`      | `string` |     Adresse mail de contact      |          contact@test.fr          |   `null`   | `default_mail` du owner si existant |


**Exemple**

```json
{
  "coords": {
    "address": "IUT Nancy-Charlemagne, 2Ter Bd Charlemagne, 54000 Nancy",
    "lat": 48.6835098,
    "long": 6.1594217
  },
  "date": "2022-03-24T10:00:00.000Z",
  "description": "wow",
  "mail": "test@test.com",
  "title": "Test"
}
```

**Données retournées**

Nouvel évènement créé

|       Clé        |   Type   |                   Description                   |               Exemple                | Par défaut | Notes |
| :--------------: | :------: | :---------------------------------------------: | :----------------------------------: | :--------: | :---: |
|     `coords`     | `object` |           Coordonnées de l'évènement            |                                      |            |       |
| `coords.address` | `string` |        Adresse textuelle de l'évènement         |  3 Rue des Bégonias, Nancy, France   |            |       |
|   `coords.lat`   | `number` |             Latitude de l'évènement             |              48.688426               |            |       |
|  `coords.long`   | `number` |            Longitude de l'évènement             |               6.168987               |            |       |
|   `createdAt`    |  `Date`  |         Date de création de l'évènement         |       2022-03-21T16:44:40.000Z       |            |       |
|      `date`      |  `Date`  |                Date l'évènement                 |       2022-03-21T16:44:40.000Z       |            |       |
|  `description`   | `string` |           Description de l'évènement            |           Incroyable fête            |   `null`   |       |
|      `mail`      | `string` |     Adresse mail de contact de l'évènement      |             test@test.fr             |   `null`   |       |
|    `owner_id`    | `string` | Id de l'utilisateur propriétaire de l'évènement | 339768db-a936-11ec-baf8-0242ac160002 |   `null`   |       |
|     `title`      | `string` |              Titre de l'évènement               |           Incroyable fête            |            |       |
|   `updatedAt`    |  `Date`  |  Date la dernière modification de l'évènement   |       2022-03-21T16:44:40.000Z       |            |       |

**Exemple**

```json
{
  "coords": {
    "address": "IUT Nancy-Charlemagne, 2Ter Bd Charlemagne, 54000 Nancy",
    "lat": 48.6835098,
    "long": 6.1594217
  },
  "createdAt": "2022-03-24T10:33:33.067Z",
  "date": "2022-05-24T10:00:00.000Z",
  "description": "wow",
  "id": "b5267d94-5346-47a4-a073-979b0bfe1939",
  "mail": null,
  "owner_id": null,
  "title": "Test",
  "updatedAt": "2022-03-24T10:33:33.067Z"
}
```

## /:id

*Chemin complet: `/api/event/:id`*

### `GET`

**Description**

Retourne l'évènement correspondant au paramètre `id`

**Paramètres**

|      Clé       |   Type    |                             Description                              |       Exemple       |
| :------------: | :-------: | :------------------------------------------------------------------: | :-----------------: |
| `participants` | `boolean` | Retourne la liste des participants avec les données des utilisateurs | `participants=true` |
|  `embedOwner`  | `boolean` |         Retourne les données du propriétaire de l'évènement          |  `embedOwner=true`  |

**Données retournées**

Évènements correspondant

|               Clé               |    Type    |                        Description                         |               Exemple                | Par défaut |        Notes         |
| :-----------------------------: | :--------: | :--------------------------------------------------------: | :----------------------------------: | :--------: | :------------------: |
|             `count`             |  `number`  |                     Nombre d'évènement                     |                  0                   |            |                      |
|            `events`             | `object[]` |                    Liste des évènements                    |                                      |            |                      |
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
      "coords": {
        "address": "IUT Nancy-Charlemagne, 2Ter Bd Charlemagne, 54000 Nancy",
        "lat": 48.6835098,
        "long": 6.1594217
      },
      "createdAt": "2022-03-23T14:17:40.000Z",
      "date": "2022-03-24T10:00:00.000Z",
      "description": "...",
      "id": "0379fc2c-aab4-11ec-8dd1-0242ac150002",
      "mail": null,
      "owner_id": "339768db-a936-11ec-baf8-0242ac160002",
      "title": "Atelier",
      "updatedAt": "2022-03-23T17:25:20.000Z",
      "participants": [
        {
          "comeToEvent": false,
          "createdAt": "2022-03-23T13:06:56.000Z",
          "id": "73b745ae-8d7c-4e38-8109-5a3bf81b99e7",
          "updatedAt": "2022-03-23T16:19:25.000Z",
          "username": "geoffrey1u"
        },
        {
          "comeToEvent": true,
          "createdAt": "2022-03-21T16:44:40.000Z",
          "id": "339768db-a936-11ec-baf8-0242ac160002",
          "updatedAt": "2022-03-24T09:59:16.000Z",
          "username": "michel43"
        }
      ],
      "comingParticipant": 1,
      "totalParticipant": 2,
      "owner": {
        "createdAt": "2022-03-21T16:44:40.000Z",
        "id": "339768db-a936-11ec-baf8-0242ac160002",
        "updatedAt": "2022-03-24T09:59:16.000Z",
        "username": "michel43"
      }
    }
  ]
}
```

### `DELETE`

`Authentification Utilisateur concerné ou Administrateur requise`

**Description**

Supprime l'évènement correspondant au paramètre `id` (soft-delete)

**Paramètres**

|      Clé      |   Type    |                   Description                   |      Exemple       |
| :-----------: | :-------: | :---------------------------------------------: | :----------------: |
| `forceDelete` | `boolean` | Supprime définitivement l'évènement (dangereux) | `forceDelete=true` |

## /:id/participants

*Chemin complet: `/api/event/:id/participants`*

### `GET`

**Description**

Retourne les participants de l'évènement correspondant au paramètre `id`

**Données retournées**

|               Clé               |    Type    |                        Description                        |               Exemple                | Par défaut |        Notes         |
| :-----------------------------: | :--------: | :-------------------------------------------------------: | :----------------------------------: | :--------: | :------------------: |
|             `count`             |  `number`  |                  Nombre de participants                   |                  0                   |            |                      |
|         `participants`          | `object[]` |                  Liste des participants                   |                                      |            |                      |
|    `participant.comeToEvent`    | `boolean`  |       Présence ou non du participant à l'évènement        |                 true                 |            |                      |
|     `participant.createdAt`     |   `Date`   |         Date de création du compte du participant         |       2022-03-21T16:44:40.000Z       |            |                      |
|        `participant.id`         |  `string`  |                    UUID du participant                    | 339768db-a936-11ec-baf8-0242ac160002 |            |                      |
|     `participant.updatedAt`     |   `Date`   | Date de la dernière modification du compte du participant |       2022-03-21T16:44:40.000Z       |            |                      |
|     `participant.username`      |  `string`  |             Nom d'utilisateur du participant              |              Jean Marc               |            |                      |
| `participant.profile_image_url` |  `string`  |                 URL de l'image de profile                 |        www.test.com/image.png        |            | `?participants=true` |

**Exemple**

```json
{
  "count": 1,
  "participants": [
    {
      "comeToEvent": true,
      "createdAt": "2022-03-21T16:44:40.000Z",
      "id": "339768db-a936-11ec-baf8-0242ac160002",
      "updatedAt": "2022-03-24T09:59:16.000Z",
      "username": "michel43"
    }
  ]
}
```

## /:id/comments

*Chemin complet: `/api/event/:id/comments`*

### `GET`

**Description**

Retourne les commentaires de l'évènement correspondant au paramètre `id`

**Paramètres**

|      Clé      |   Type    |                   Description                   |      Exemple       |
| :-----------: | :-------: | :---------------------------------------------: | :----------------: |
| `embedAuthor` | `boolean` | Retourne les données de l'auteur du commentaire | `embedAuthor=true` |

**Données retournées**

Commentaires de l'évènement correspondant

|            Clé             |    Type    |                      Description                       |               Exemple                | Par défaut |        Notes        |
| :------------------------: | :--------: | :----------------------------------------------------: | :----------------------------------: | :--------: | :-----------------: |
|          `count`           |  `number`  |                 Nombre de commentaires                 |                  0                   |            |                     |
|         `comments`         | `object[]` |                 Liste des commentaires                 |                                      |            |                     |
|    `comment.author_id`     |  `string`  |                    UUID de l'auteur                    | 339768db-a936-11ec-baf8-0242ac160002 |            |                     |
|    `comment.createdAt`     |   `Date`   |            Date de création du commentaire             |       2022-03-21T16:44:40.000Z       |            |                     |
|     `comment.event_id`     |  `string`  |                  UUID de l'évènement                   | 339768db-a936-11ec-baf8-0242ac160002 |            |                     |
|        `comment.id`        |  `string`  |                  UUID du commentaire                   | 339768db-a936-11ec-baf8-0242ac160002 |            |                     |
|     `comment.message`      |  `string`  |                 Message du commentaire                 |          C'était trop cool           |            |                     |
|    `comment.updatedAt`     |   `Date`   |    Date de la dernière modification du commentaire     |       2022-03-21T16:44:40.000Z       |            |                     |
|      `comment.author`      |  `object`  |                 Auteur du commentaire                  |                                      |            | `?embedAuthor=true` |
|     `author.createdAt`     |   `Date`   |         Date de création du compte de l'auteur         |       2022-03-21T16:44:40.000Z       |            | `?embedAuthor=true` |
|        `author.id`         |  `string`  |                    UUID de l'auteur                    | 339768db-a936-11ec-baf8-0242ac160002 |            | `?embedAuthor=true` |
|     `author.updatedAt`     |   `Date`   | Date de la dernière modification du compte de l'auteur |       2022-03-21T16:44:40.000Z       |            | `?embedAuthor=true` |
|     `author.username`      |  `string`  |            Nom de l'utilisateur de l'auteur            |              JeanMarc73              |            | `?embedAuthor=true` |
| `author.profile_image_url` |  `string`  |               URL de l'image de profile                |        www.test.com/image.png        |            | `?embedAuthor=true` |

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
      "updatedAt": "2022-03-23T13:13:44.000Z",
      "author": {
        "createdAt": "2022-03-21T16:44:40.000Z",
        "id": "339768db-a936-11ec-baf8-0242ac160002",
        "updatedAt": "2022-03-24T09:59:16.000Z",
        "username": "michel43"
      }
    }
  ],
  "count": 1
}
```

### `POST`

**Description**

Créé un commentaire sur l'évènement correspondant au paramètre `id`

**Données du Body**

|    Clé    |   Type   |      Description       | Exemple | Par défaut |  Notes   |
| :-------: | :------: | :--------------------: | :-----: | :--------: | :------: |
| `message` | `string` | Message du commentaire |         |            | `requis` |

**Données retournées**

Commentaires de l'évènement correspondant

|     Clé     |   Type   |                      Description                       |               Exemple                | Par défaut | Notes |
| :---------: | :------: | :----------------------------------------------------: | :----------------------------------: | :--------: | :---: |
| `createdAt` |  `Date`  |         Date de création du compte de l'auteur         |       2022-03-21T16:44:40.000Z       |            |       |
|    `id`     | `string` |                  UUID du commentaire                   | 339768db-a936-11ec-baf8-0242ac160002 |            |       |
| `author_id` | `string` |                    UUID de l'auteur                    | 339768db-a936-11ec-baf8-0242ac160002 |            |       |
| `event_id`  | `string` |                  UUID de l'évènement                   | 339768db-a936-11ec-baf8-0242ac160002 |            |       |
| `updatedAt` |  `Date`  | Date de la dernière modification du compte de l'auteur |       2022-03-21T16:44:40.000Z       |            |       |
|  `message`  | `string` |            Nom de l'utilisateur de l'auteur            |              JeanMarc73              |            |       |

**Exemple**

```json
{
  "author_id": "5cd0fd17-0e78-4320-89c6-0cb02721b72c",
  "createdAt": "2022-03-29T12:30:58.761Z",
  "event_id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
  "id": "79a3f481-78ad-4024-b02f-8f198406ebb5",
  "message": "Trop ouf",
  "updatedAt": "2022-03-29T12:30:58.761Z"
}
```

## /:id/join-event

*Chemin complet: `/api/event/:id/join-event`*

### `POST`

**Description**

Inscript un utilisateur non-connecté à l'évènement correspondant au paramètre `id`

**Données du Body**

|      Clé      |   Type   |              Description               | Exemple | Par défaut |  Notes   |
| :-----------: | :------: | :------------------------------------: | :-----: | :--------: | :------: |
|  `username`   | `string` |           Nom du participant           |         |            | `requis` |
| `comeToEvent` | `string` | Indique si le participant vient ou non |         |  `false`   |          |

```json
{
    "username": "Gérarzd",
    "comeToEvent": true
}
```

**Données retournées**

Commentaires de l'évènement correspondant

|      Clé      |   Type    |                 Description                  |               Exemple                | Par défaut |                   Notes                   |
| :-----------: | :-------: | :------------------------------------------: | :----------------------------------: | :--------: | :---------------------------------------: |
|   `user_id`   | `string`  |               UUID de l'auteur               | 339768db-a936-11ec-baf8-0242ac160002 |   `null`   | `null` si l'utilisateur n'a pas de compte |
|  `event_id`   | `string`  |             UUID de l'évènement              | 339768db-a936-11ec-baf8-0242ac160002 |            |                                           |
| `comeToEvent` | `boolean` | Présence ou non du participant à l'évènement |                 true                 |            |                                           |
|  `username`   | `string`  |              Nom du participant              | 339768db-a936-11ec-baf8-0242ac160002 |   `null`   |    `null` si l'utilisateur a un compte    |

**Exemple**

```json
{
  "user_id": null,
  "comeToEvent": true,
  "event_id": "6bcd888f-5ed2-4d85-9f90-6bd5cd2412e9",
  "username": "Gérarzd"
}
```

## /:id/join-event/auth

*Chemin complet: `/api/event/:id/join-event`*

### `POST`

**Description**

Inscript un utilisateur non-connecté à l'évènement correspondant au paramètre `id`

**Données du Body**

|      Clé      |   Type   |              Description               | Exemple | Par défaut | Notes |
| :-----------: | :------: | :------------------------------------: | :-----: | :--------: | :---: |
| `comeToEvent` | `string` | Indique si le participant vient ou non |         |  `false`   |       |

```json
{
    "comeToEvent": true
}
```

**Données retournées**

Commentaires de l'évènement correspondant

|      Clé      |   Type    |                 Description                  |               Exemple                | Par défaut |                   Notes                   |
| :-----------: | :-------: | :------------------------------------------: | :----------------------------------: | :--------: | :---------------------------------------: |
|   `user_id`   | `string`  |               UUID de l'auteur               | 339768db-a936-11ec-baf8-0242ac160002 |   `null`   | `null` si l'utilisateur n'a pas de compte |
|  `event_id`   | `string`  |             UUID de l'évènement              | 339768db-a936-11ec-baf8-0242ac160002 |            |                                           |
| `comeToEvent` | `boolean` | Présence ou non du participant à l'évènement |                 true                 |            |                                           |
|  `username`   | `string`  |              Nom du participant              | 339768db-a936-11ec-baf8-0242ac160002 |   `null`   |    `null` si l'utilisateur a un compte    |

**Exemple**

```json
{
  "user_id": "6bcd888f-5ef2-4d85-9f90-6bd5cd2412e9",
  "comeToEvent": true,
  "event_id": "6bcd888f-5ed2-4d85-9f90-6bd5cd2412e9",
  "username": null
}
```

## /:id/invite-event/:user_id

*Chemin complet: `/api/event/:id/join-event/user_id`*

### `POST`

**Description**

Inscript un utilisateur `user_id` à l'évènement correspondant au paramètre `id`

**Données du Body**

|      Clé      |   Type   |              Description               | Exemple | Par défaut | Notes |
| :-----------: | :------: | :------------------------------------: | :-----: | :--------: | :---: |
| `comeToEvent` | `string` | Indique si le participant vient ou non |         |  `false`   |       |

```json
{
    "comeToEvent": true
}
```