# Checkpoint REST API

Petit projet Express + MongoDB pour gérer des `User`.

## Prérequis
- Node.js
- MongoDB local (ou URI MongoDB)

## Installation

```bash
npm install
```

Créez un fichier `.env` à la racine avec au minimum :

```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/checkpoint_rest_api
```

## Démarrer

```bash
npm run dev
# ou
npm start
```

Le serveur démarre après la connexion à MongoDB.

## Importer la collection Postman
1. Ouvrir Postman
2. `File -> Import` puis choisir `postman_collection.json` à la racine du projet
3. La variable `baseUrl` est initialisée sur `http://localhost:5000`.

## Endpoints (exemples)

- GET /users
  - URL: `{{baseUrl}}/users`
- POST /users
  - URL: `{{baseUrl}}/users`
  - Headers: `Content-Type: application/json`
  - Body (raw JSON):
    ```json
    {
      "name": "Alice",
      "email": "alice@example.com",
      "age": 30
    }
    ```
- PUT /users/:id
  - URL: `{{baseUrl}}/users/:id`
  - Headers: `Content-Type: application/json`
  - Body (raw JSON) exemple :
    ```json
    {
      "name": "Alice Updated",
      "age": 31
    }
    ```
- DELETE /users/:id
  - URL: `{{baseUrl}}/users/:id`

## Notes
- Assurez-vous d'envoyer le header `Content-Type: application/json` pour les requêtes POST/PUT.
- Si vous utilisez MongoDB distant, mettez à jour `MONGODB_URI` dans `.env`.

---
