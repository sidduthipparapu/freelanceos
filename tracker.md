# FreelanceOS — Setup & Run Tracker

This file records the setup steps for the GitHub project. It does not change application logic.

## 1. Project structure

- `backend/` — Node.js + Express API, MongoDB connection, authentication and API routes.
- `frontend/` — React application (Create React App).
- `backend/package.json` and `frontend/package.json` — dependencies and scripts.
- `backend/package-lock.json` and `frontend/package-lock.json` — locked dependency versions.

## 2. Required software

Install these before running the project:

1. **Node.js (LTS)** — install Node.js 20 LTS (or a compatible current LTS release). npm is included with Node.
2. **MongoDB** — choose one:
   - MongoDB Community Server running locally, or
   - MongoDB Atlas cluster and its connection URI.
3. **Visual Studio Code** (or another editor).
4. **Git** is optional if you already downloaded the ZIP.

Verify Node and npm in a terminal:

```bash
node -v
npm -v
```

## 3. Install backend dependencies

Open Terminal 1 in VS Code:

```bash
cd freelanceos-main/backend
npm ci
```

If `npm ci` reports that the lockfile is out of sync, stop and inspect the package files rather than deleting the lockfile automatically.

## 4. Configure backend environment variables

Create a file named `.env` inside the `backend/` folder. The repository does not include this file.

Add:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/freelanceos
JWT_SECRET=replace_this_with_a_long_random_secret
```

For MongoDB Atlas, replace `MONGO_URI` with your Atlas connection string. Ensure the database user's credentials and Atlas network access are configured.

Do not commit `.env` or share the JWT secret publicly.

## 5. Install frontend dependencies

Open Terminal 2 in VS Code:

```bash
cd freelanceos-main/frontend
npm ci
```

The frontend API utility defaults to `http://localhost:5000`, so no frontend `.env` file is required for the default local setup.

Optional: if your backend runs at a different URL, create `frontend/.env` with:

```env
REACT_APP_BACKEND_URL=http://localhost:5000
```

Restart the React development server after changing frontend environment variables.

## 6. Start MongoDB

### Option A — MongoDB is installed as a Windows service

Start the MongoDB service from Windows Services (if it is not already running). No extra terminal is needed.

### Option B — Start MongoDB with Docker

From the repository root:

```powershell
docker compose up -d mongodb
```

This starts MongoDB on `127.0.0.1:27019` and stores data in the `mongodb-data` Docker volume.

Stop MongoDB with:

```powershell
docker compose stop mongodb
```

### Option C — Start MongoDB manually

Open Terminal 3 and run the MongoDB server command appropriate for your installation. A common Windows installation command is:

```powershell
mongod
```

If `mongod` is not recognized, MongoDB's `bin` directory is not on PATH; use the full path to `mongod.exe` or start the configured Windows service instead.

### Option D — MongoDB Atlas

If using Atlas, you do not need to run a local MongoDB process. Confirm the Atlas URI is in `backend/.env`.

## 7. Run the application

Keep the backend and frontend running in separate terminals.

**Terminal 1 — Backend** (from `freelanceos-main/backend`):

```bash
npm run dev
```

Expected message includes `Server running on port 5000`. The backend also logs whether MongoDB connected successfully. The API root can be checked at `http://localhost:5000/`.

**Terminal 2 — Frontend** (from `freelanceos-main/frontend`):

```bash
npm start
```

The React app should open at:

```text
http://localhost:3000
```

### How many terminals?

- **Using MongoDB Atlas:** 2 terminals (backend + frontend).
- **Using local MongoDB as a Windows service:** 2 terminals (backend + frontend).
- **Running local MongoDB manually with `mongod`:** 3 terminals (MongoDB + backend + frontend).

Do not close the terminals while you are using the development application.

## 8. Available commands

### Backend (`backend/`)

```bash
npm ci          # install exact dependencies from package-lock.json
npm run dev     # run API with nodemon
npm start       # run API without nodemon
```

### Frontend (`frontend/`)

```bash
npm ci          # install exact dependencies from package-lock.json
npm start       # start React development server
npm test        # run frontend tests
npm run build   # create production build
```

## 9. Troubleshooting checklist

- **`MONGO_URI` is undefined / MongoDB connection error:** check that `backend/.env` exists and contains a valid `MONGO_URI`.
- **`ECONNREFUSED 127.0.0.1:27017`:** local MongoDB is not running, or the URI/port is wrong. Start MongoDB or use Atlas.
- **`JWT_SECRET` problems:** ensure `backend/.env` contains a non-empty `JWT_SECRET`, then restart the backend.
- **Frontend cannot reach API:** confirm backend is running on port 5000 and `REACT_APP_BACKEND_URL` (if set) matches it.
- **Port already in use:** stop the other process using port 3000 or 5000, or configure a different port and update the frontend API URL accordingly.
- **Dependencies fail to install:** verify Node/npm versions and run `npm ci` from the correct folder (`backend` or `frontend`).
- **Login/register fails:** check backend terminal output and confirm MongoDB connected. This repository does not provide a pre-seeded demo account; register a user through the app.

## 10. Design-only change tracking

When using the design-redesign prompt supplied separately:

- [x] Keep all backend files unchanged.
- [x] Keep frontend JavaScript/JSX, routes, API calls, context, and business logic unchanged.
- [x] Keep `package.json` and lockfiles unchanged; do not add UI libraries or packages.
- [x] Only existing CSS files may be edited for visual redesign (`frontend/src/App.css`).
- [x] This `tracker.md` is the only requested documentation addition.
- [ ] Verify login, registration, dashboard, clients, projects, sessions, invoices, and profile screens. (`/login` and `/register` verified live in browser; authenticated routes require running backend + MongoDB with `backend/.env` configured.)
- [ ] Verify desktop, tablet, and mobile layouts. (`/login` and `/register` verified at 1280×800 and 390×844; authenticated screens and tablet breakpoint verified via production CSS build and DOM/inline-style inspection.)
- [ ] Confirm all existing actions and API-backed features still work. (Requires local MongoDB + `backend/.env` to test end-to-end API CRUD flows.)
