# `/user`

## `GET`

### Description

Retourne tous les utilisateurs

### Données retournées

Liste de tous les utilisateurs

#### Exemple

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

## `POST`

### Description

Créé un nouvel utilisateur

### Request Body Example

  ```json
  {
    "default_email": "test@test.fr", //Optional
    "password": "incroyablemdp",
    "username": "jean-marc",
  }
  ```

### Response Data

Nouvel utilisateur créé

# `/user/:id`

## `GET`

### Description

Retourne l'utilisateur correspondant au paramètre `id`

### Données retournées

Utilisateur correspondant

#### Exemple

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

## `DELETE`

### Description

Supprime l'utilisateur correspondant au paramètre `id` (soft-delete)

# `/user/:id/restore`

## `POST`

### Description

Restaure l'utilisateur correspondant au paramètre `id` s'il a été solf-delete

# `/user/:id/self-event`

## `GET`

### Description

Retourne tous les évènements où l'utilisateur correspondant au paramètre `id` est propriétaire

### Paramètres

| Clé          | Type    | Description                                                          | Exemple           |
|--------------|---------|----------------------------------------------------------------------|-------------------|
| participants | boolean | Retourne la liste des participants avec les données des utilisateurs | participants=true |
| embedOwner   | boolean | Retourne les données du propriétaire de l'évènement                  | embedOwner=true   |

### Données retournées

Liste de tous les évènements correspondants

#### Exemple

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

# `/user/:id/joined-event`

## `GET`

### Description

Retourne tous les évènements auxquels participe l'utilisateur correspondant au paramètre `id`

### Paramètres

| Clé          | Type    | Description                                                          | Exemple           |
|--------------|---------|----------------------------------------------------------------------|-------------------|
| participants | boolean | Retourne la liste des participants avec les données des utilisateurs | participants=true |

### Données retournées

Liste de tous les évènements correspondants

#### Exemple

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

# `/event`

## `GET`

### Description

Retourne tous les évènements

### Paramètres

| Clé          | Type    | Description                                                          | Exemple           |
|--------------|---------|----------------------------------------------------------------------|-------------------|
| participants | boolean | Retourne la liste des participants avec les données des utilisateurs | participants=true |
| embedOwner   | boolean | Retourne les données du propriétaire de l'évènement                  | embedOwner=true   |

### Données retournées

Liste de tous les évènements

#### Exemple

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
      "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut placerat nunc sed odio imperdiet, eget laoreet est condimentum. Fusce fermentum ipsum nibh, mollis tempor mi molestie id.",
      "id": "0379fc2c-aab4-11ec-8dd1-0242ac150002",
      "mail": null,
      "owner_id": "339768db-a936-11ec-baf8-0242ac160002",
      "title": "Atelier",
      "updatedAt": "2022-03-23T14:17:47.000Z",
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
        "address": "IUT Nancy-Charlemagne, 2Ter Bd Charlemagne, 54000 Nancy",
        "lat": 48.6835098,
        "long": 6.1594217
      },
      "createdAt": "2022-03-23T14:17:40.000Z",
      "date": "2022-03-24T10:00:00.000Z",
      "description": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Ut placerat nunc sed odio imperdiet, eget laoreet est condimentum. Fusce fermentum ipsum nibh, mollis tempor mi molestie id.",
      "id": "0379fc2c-aab4-11ec-8dd1-0242ac150002",
      "mail": null,
      "owner_id": "339768db-a936-11ec-baf8-0242ac160002",
      "title": "Atelier",
      "updatedAt": "2022-03-23T14:17:47.000Z",
      "participants": [],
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
      "coords": {
        "address": "IUT Nancy-Charlemagne, 2Ter Bd Charlemagne, 54000 Nancy",
        "lat": 48.6835098,
        "long": 6.1594217
      },
      "createdAt": "2022-03-23T14:40:12.000Z",
      "date": "2022-03-24T10:00:00.000Z",
      "description": "wow",
      "id": "24876bb5-3a6f-4d08-93c7-214bf889de5a",
      "mail": "test@test.com",
      "owner_id": "339768db-a936-11ec-baf8-0242ac160002",
      "title": "Test",
      "updatedAt": "2022-03-23T14:45:53.000Z",
      "owner": {
        "createdAt": "2022-03-21T16:44:40.000Z",
        "id": "339768db-a936-11ec-baf8-0242ac160002",
        "updatedAt": "2022-03-23T14:13:04.000Z",
        "username": "michel43"
      }
    }
  ]
}
```

## `POST`

### Description

Créé un nouvel évènement

### Request Body Example

  ```json
  {
    "coords": {
      "address": "IUT Nancy-Charlemagne, 2Ter Bd Charlemagne, 54000 Nancy",
      "lat": 48.6835098,
      "long": 6.1594217
    },
    "date": "2022-03-24T10:00:00.000Z",
    "description": "wow",
    "mail": "test@test.com", // Optionel, l'adresse mail par défaut du propriétaire sera utilisé sir existant
    "owner_id": "339768db-a936-11ec-baf8-0242ac160002",
    "title": "Test"
  }
  ```

### Response Data

Nouvel évènement créé

# `/event/:id`

## `GET`

### Description

Retourne l'évènement correspondant au paramètre `id`

### Paramètres

| Clé        | Type    | Description                                         | Exemple         |
|------------|---------|-----------------------------------------------------|-----------------|
| embedOwner | boolean | Retourne les données du propriétaire de l'évènement | embedOwner=true |

### Données retournées

Évènement correspondant

#### Exemple

```json
{
  "coords": {
    "address": "3 Rue des Bégonias, Nancy, France",
    "lat": 48.688426,
    "long": 6.168987
  },
  "date": "2022-03-21T16:44:40.000Z",
  "description": "...",
  "id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
  "mail": "test@test.com",
  "owner_id": "339768db-a936-11ec-baf8-0242ac160002",
  "title": "Incroyable fête"
}
```

`embedOwner=true`

```json
{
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
```

## `DELETE`

### Description

Supprime l'utilisateur correspondant au paramètre `id` (soft-delete)

# `/event/:id/comments`

## `GET`

### Description

Retourne les commentaiers de l'évènement correspondant au paramètre `id`

### Paramètres

| Clé         | Type    | Description                                         | Exemple          |
|-------------|---------|-----------------------------------------------------|------------------|
| embedAuthor | boolean | Retourne les données de l'auteur du commentaire     | embedAuthor=true |

### Données retournées

Commentaires de l'évènements correspondant

#### Exemple

```json
{
  "comments": [
    {
      "author_id": "339768db-a936-11ec-baf8-0242ac160002",
      "createdAt": "2022-03-21T16:59:58.000Z",
      "event_id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
      "id": "56f40716-a938-11ec-baf8-0242ac160002",
      "message": "...",
      "updatedAt": "2022-03-22T09:16:52.000Z"
    }
  ],
  "count": 1
}
```

`embedAuthor=true`

```json
{
  "comments": [
    {
      "author_id": "339768db-a936-11ec-baf8-0242ac160002",
      "createdAt": "2022-03-21T16:59:58.000Z",
      "event_id": "fdb8da9e-a936-11ec-baf8-0242ac160002",
      "id": "56f40716-a938-11ec-baf8-0242ac160002",
      "message": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Duis rutrum sapien at quam ultrices condimentum. ",
      "updatedAt": "2022-03-23T13:13:44.000Z",
      "author": {
        "createdAt": "2022-03-21T16:44:40.000Z",
        "id": "339768db-a936-11ec-baf8-0242ac160002",
        "updatedAt": "2022-03-23T16:19:52.000Z",
        "username": "michel43"
      }
    }
  ],
  "count": 1
}
```

# `/admin`

## `GET`

### Description

Retourne tous les administrateurs

### Données retournées

Liste de tous les administrateurs

#### Exemple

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

# `/admin/:id`

## `GET`

### Description

Retourne l'administrateur correspondant au paramètre `id`

### Données retournées

Administrateur correspondant

#### Exemple

```json
{
  "createdAt": "2022-03-21T16:43:01.000Z",
  "id": "0cab27bc-a935-11ec-baf8-0242ac160002",
  "updatedAt": "2022-03-21T16:43:10.000Z",
  "username": "jeanmarc2"
}
```
