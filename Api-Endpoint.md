`/api/user` -> [[User Endpoint]]
`/api/event` -> [[Event Endpoint]]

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
