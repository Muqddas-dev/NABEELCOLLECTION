# Nabeel - Fullstack (frontend + backend)

This package contains the original frontend you uploaded (in /client) and a basic Node.js + Express backend (in /backend).

## How to run (locally)

1. Install Node.js (>=16) and npm.
2. Open a terminal and go to the backend folder:
   ```
   cd backend
   npm install
   npm run migrate
   npm start
   ```
3. The server listens on port 4000 by default. It serves the frontend from the `/client` folder.

## What I added
- `backend/server.js` — Express server serving API endpoints:
  - `GET /api/products`
  - `GET /api/products/:id`
  - `POST /api/contact`
- SQLite database at `backend/data/app.db` (created by `npm run migrate`)
- `package.json`, `migrate.js`, `.env.example`, and README.

## Notes
- This is a starter backend to integrate with the frontend. You may want to:
  - Add authentication
  - Harden validation and security
  - Replace SQLite with a production DB
  - Configure environment variables in `.env`
