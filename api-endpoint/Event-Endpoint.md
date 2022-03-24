# Event Endpoint

*Racine: `/api/event`*

## /

*Chemin complet: `/api/event`*

### `GET`

**Description**

Retourne tous les évènements

**Données retournées**

|            Clé            |    Type    |                        Description                        |               Exemple                | Par défaut |        Notes         |
| :-----------------------: | :--------: | :-------------------------------------------------------: | :----------------------------------: | :--------: | :------------------: |
|          `count`          |  `number`  |                    Nombre d'évènement                     |                  0                   |            |                      |
|         `events`          | `object[]` |                   Liste des évènements                    |                                      |            |                      |
|      `event.coords`       |  `object`  |                Coordonnées de l'évènement                 |                                      |            |                      |
|     `coords.address`      |  `string`  |             Adresse textuelle de l'évènement              |  3 Rue des Bégonias, Nancy, France   |            |                      |
|       `coords.lat`        |  `number`  |                  Latitude de l'évènement                  |              48.688426               |            |                      |
|       `coords.long`       |  `number`  |                 Longitude de l'évènement                  |               6.168987               |            |                      |
|     `event.createdAt`     |   `Date`   |              Date de création de l'évènement              |       2022-03-21T16:44:40.000Z       |            |                      |
|       `event.date`        |   `Date`   |                     Date l'évènement                      |       2022-03-21T16:44:40.000Z       |            |                      |
|    `event.description`    |  `string`  |                Description de l'évènement                 |           Incroyable fête            |            |                      |
|       `event.mail`        |  `string`  |          Adresse mail de contact de l'évènement           |             test@test.fr             |   `null`   |                      |
|     `event.owner_id`      |  `string`  |      Id de l'utilisateur propriétaire de l'évènement      | 339768db-a936-11ec-baf8-0242ac160002 |   `null`   |                      |
|       `event.title`       |  `string`  |                   Titre de l'évènement                    |           Incroyable fête            |            |                      |
|     `event.updatedAt`     |   `Date`   |       Date la dernière modification de l'évènement        |       2022-03-21T16:44:40.000Z       |            |                      |
| `event.comingParticipant` |  `number`  |      Nombre de participants ayant validé leur venue       |                  10                  |            | `?participants=true` |
| `event.totalParticipant`  |  `number`  |               Nombre total de participants                |                  20                  |            | `?participants=true` |
|   `event.participants`    | `object[]` |           Liste des participants de l'évènement           |                                      |            | `?participants=true` |
| `participant.comeToEvent` | `boolean`  |       Présence ou non du participant à l'évènement        |                 true                 |            | `?participants=true` |
|  `participant.createdAt`  |   `Date`   |         Date de création du compte du participant         |       2022-03-21T16:44:40.000Z       |            | `?participants=true` |
|     `participant.id`      |  `string`  |                    UUID du participant                    | 339768db-a936-11ec-baf8-0242ac160002 |            | `?participants=true` |
|  `participant.updatedAt`  |   `Date`   | Date de la dernière modification du compte du participant |       2022-03-21T16:44:40.000Z       |            | `?participants=true` |
|  `participant.username`   |  `string`  |             Nom d'utilisateur du participant              |              Jean Marc               |            | `?participants=true` |
|          `owner`          |  `object`  |                Propriétaire de l'évènement                 |                                      |   `null`   |  `?embedOwner=true`  |
|     `owner.createdAt`     |   `Date`   |              Date de création du propriétaire              |       2022-03-21T16:44:40.000Z       |            |  `?embedOwner=true`  |
|        `owner.id`         |  `string`  |                    UUID du propriétaire                    | 339768db-a936-11ec-baf8-0242ac160002 |            |  `?embedOwner=true`  |
|     `owner.updatedAt`     |   `Date`   | Date de la dernière modification du compte du propriétaire |       2022-03-21T16:44:40.000Z       |            |  `?embedOwner=true`  |
|     `owner.username`      |  `string`  |            Nom de l'utilisateur du propriétaire            |              JeanMarc73              |            |  `?embedOwner=true`  |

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