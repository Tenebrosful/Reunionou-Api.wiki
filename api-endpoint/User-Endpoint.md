# User Endpoint

*Racine: `/api/user`*

## `/`

*Chemin complet: `/api/user`*

### `GET`

#### Description

Retourne tous les utilisateurs

#### Données retournées

Liste de tous les utilisateurs

##### Exemple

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

#### Description

Créé un nouvel utilisateur

#### Request Body Example

  ```json
  {
    "default_email": "test@test.fr", //Optional
    "password": "incroyablemdp",
    "username": "jean-marc",
  }
  ```

### Response Data

Nouvel utilisateur créé
