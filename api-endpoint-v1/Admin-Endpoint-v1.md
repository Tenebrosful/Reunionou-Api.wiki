# Admin Endpoint

*Racine: `/api/admin`*

## /

*Chemin complet: `/api/admin`*

### `GET`

**Description**

Retourne tous les administrateurs

**Données retournées**

|        Clé        |    Type    |                     Description                      |               Exemple                | Par défaut | Notes |
| :---------------: | :--------: | :--------------------------------------------------: | :----------------------------------: | :--------: | :---: |
|      `count`      |  `number`  |               Nombre d'administrateurs               |                  0                   |            |       |
|     `admins`      | `object[]` |                   Administrateurs                    |                                      |            |       |
| `admin.createdAt` |   `Date`   |         Date de création de l'administrateur         |       2022-03-21T16:44:40.000Z       |            |       |
|     `user.id`     |  `string`  |               UUID de l'administrateur               | 339768db-a936-11ec-baf8-0242ac160002 |            |       |
| `user.updatedAt`  |   `Date`   | Date de la dernière modification de l'administrateur |       2022-03-21T16:44:40.000Z       |            |       |
|  `user.username`  |  `string`  |        Nom d'utilisateur de l'administrateur         |              JeanMarc73              |            |       |

**Exemple**

```json
{
  "admins": [
    {
      "createdAt": "2022-03-21T16:43:01.000Z",
      "id": "0cab27bc-a935-11ec-baf8-0242ac160002",
      "updatedAt": "2022-03-21T16:43:10.000Z",
      "username": "jeanmarc2"
    }
  ],
  "count": 1
}
```

## /:id

*Chemin complet: `/api/admin/:id`*

### `GET`

**Description**

Retourne l'administrateur correspondant au paramètre `id`

**Données retournées**

|     Clé     |   Type   |                     Description                      |               Exemple                | Par défaut | Notes |
| :---------: | :------: | :--------------------------------------------------: | :----------------------------------: | :--------: | :---: |
| `createdAt` |  `Date`  |         Date de création de l'administrateur         |       2022-03-21T16:44:40.000Z       |            |       |
|    `id`     | `string` |               UUID de l'administrateur               | 339768db-a936-11ec-baf8-0242ac160002 |            |       |
| `updatedAt` |  `Date`  | Date de la dernière modification de l'administrateur |       2022-03-21T16:44:40.000Z       |            |       |
| `username`  | `string` |        Nom d'utilisateur de l'administrateur         |              JeanMarc73              |            |       |

**Exemple**

```json
{
  "createdAt": "2022-03-21T16:43:01.000Z",
  "id": "0cab27bc-a935-11ec-baf8-0242ac160002",
  "updatedAt": "2022-03-21T16:43:10.000Z",
  "username": "jeanmarc2"
}
```