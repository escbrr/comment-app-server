# Comment App Server

A Node.js and Express learning project that provides registration and sign-in endpoints for the [Comment App](https://github.com/escobarrro/comment-app). It uses Knex.js to connect to PostgreSQL.

> **Project status and security:** This is an unfinished learning project, not suitable for production or real user accounts. The current authentication implementation does not correctly verify passwords and does not safely hash passwords. Do not deploy it with real credentials or personal data. It should be updated to use password hashing and verification, robust input validation, secure error handling, and configuration through environment variables before being used beyond local experimentation.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/register` | Accepts `name`, `email`, and `password` in a JSON request body. |
| `POST` | `/signin` | Accepts `email` and `password` in a JSON request body. |

The API uses a PostgreSQL database with `login` and `users` tables. Database schema/migrations are not included in this repository, so the database must be set up separately.

## Tech stack

- Node.js
- Express
- PostgreSQL
- Knex.js
- CORS

## Run locally

Requirements: Node.js, npm, and a PostgreSQL database with the expected tables.

1. Install dependencies:

   ```bash
   npm install
   ```

2. Configure the database environment variables used by `server.js`:

   ```text
   DATABASE_URL=
   DATABASE_HOST=
   DATABASE_USER=
   DATABASE_PW=
   DATABASE_DB=
   ```

3. Start the server:

   ```bash
   node server.js
   ```

The server listens on port `3000`.

## Related project

The React client is in [`comment-app`](https://github.com/escobarrro/comment-app).

## Before production use

- Implement password hashing and verification with a maintained password-hashing library.
- Validate and normalize request data; return appropriate HTTP status codes.
- Keep secrets out of source control and configure CORS for trusted origins only.
- Add database migrations, automated tests, and documented API examples.
- Remove `node_modules` from version control and use `.gitignore` to exclude it.
