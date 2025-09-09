Nabeel Collection - Fullstack (Frontend + Backend)

This package contains:
- /client  -> frontend (static files)
- /backend -> Node.js + Express backend (serves API and static frontend), SQLite DB, uploads/

Run locally:
1. cd backend
2. npm install
3. cp .env.example .env   (edit ADMIN_PASSWORD change me if desired)
4. npm run migrate
5. npm start
6. Open http://localhost:4000

Deploying to Render (quick):
1. Create a GitHub repo and push this project.
2. On Render, create a new "Web Service" and connect your repo.
3. Set the build command to: `cd backend && npm install`
   Start command: `cd backend && npm start`
4. Add environment variable `ADMIN_PASSWORD` in Render dashboard.
5. Deploy — Render will give you a public URL.

Deploying to Railway (quick):
1. Create a GitHub repo and push this project.
2. On Railway, create a new project and connect the repo.
3. Set the root to `/backend` (or configure start: `npm start` in backend).
4. Ensure environment variable `ADMIN_PASSWORD` is set.
5. Deploy and copy the generated URL.

Notes:
- Uploaded images are stored in /backend/uploads. For production, consider using S3 or external storage.
- SQLite is used for simplicity. For production, use PostgreSQL or MySQL.
