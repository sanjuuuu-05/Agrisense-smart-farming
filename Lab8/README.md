# TrackGuard: Railway Track Safety (Lab Exercise 8)

A full stack app to report, track and close railway track defects.
React + Tailwind CSS → Axios → Express → Mongoose → MongoDB.

**Module:** Track Defect Management. Stations and records are invented sample data.

## 1. Run it (Windows PowerShell)

You need Node.js 20.19+ or 22.12+, and MongoDB in one of two forms:

* **Local:** install *MongoDB Community Server* and keep "Install as a Service" ticked. No configuration needed.
* **Cloud:** create a free MongoDB Atlas cluster, then in `server` run `copy .env.example .env` and put your
  connection string in `MONGODB_URI` (add `/trackguard` before the `?`).

Avoid `&` in folder names; it breaks npm scripts on Windows.

Terminal 1:

```powershell
cd trackguard\server
npm install
npm run seed      # 16 sample records. It CLEARS the defects collection first.
npm run dev       # nodemon. "npm start" also works
```

Terminal 2:

```powershell
cd trackguard\client
npm install
npm run dev
```

Open http://localhost:5173

## 2. Folder structure

```
server/
  server.js        starts the app          app.js        CORS, JSON, routes
  routes/          URL → controller        controllers/  logic and error handling
  models/          Mongoose schema         database/     connect, seed, export
  tests/           15 API tests
client/src/
  api/             Axios calls             components/   Header, Navigation, Form, Table, Footer...
  pages/           one file per screen     context/      toasts and dropdown options
```

## 3. REST API (base: http://localhost:5000)

`/api/items` is the path in the lab sheet. `/api/defects` is the same API under the domain name.
`:id` accepts a MongoDB `_id` or a code such as `TG-0001`.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/items | All records |
| GET | /api/items/:id | One record (path parameter) |
| GET | /api/items?category=Rail Fracture | Filter (query parameter) |
| GET | /api/items/category/Drainage | Filter (path parameter) |
| GET | /api/items/section/LHV?status=Open | Path and query together |
| POST | /api/items | Add |
| PUT | /api/items/:id | Full update |
| PATCH | /api/items/:id/status | Change status only |
| DELETE | /api/items/:id | Delete |
| GET | /api/items/stats | Dashboard numbers |
| GET | /api/meta, /api/health | Dropdown options, server check |

Query parameters: `category, severity, status, section, line, search, sort (newest|oldest|severity|km), page, limit`.
Status codes: 200, 201, 400 (invalid), 404 (not found), 409 (duplicate), 500.

## 4. Validation

| Check | Rule |
|---|---|
| Empty fields | title, category, severity, section, line, km, inspector, email, date |
| Invalid input | title 5–80 characters; letters-only name; email format; km inside the section; no future date; speed 10–130 |
| Cross-field | an unresolved Critical defect needs a speed limit |
| Duplicate | one unresolved defect per category + section + line + km (controller check and unique index) |

Rules run in React (`utils/validate.js`) for quick feedback and again in Mongoose, because anyone can call the API directly.

## 5. Test the API in Thunder Client or Postman

Import `docs/TrackGuard.postman_collection.json`, run `npm run seed`, then send the requests from top to bottom.
"Add record" returns a code; the update, status and delete requests use the `code` collection variable
(set to `TG-0017`, the first code after seeding). Change it if yours differs.

Automated tests (MongoDB running, uses a separate `trackguard_test` database): `cd server`, then `npm test`.

## 6. Submission checklist

- [ ] React source: `client/`
- [ ] Express source: `server/`
- [ ] MongoDB collection: `server/database/defects.json` (refresh with `npm run export`), plus a screenshot of
      `trackguard > defects` in MongoDB Compass
- [ ] API testing screenshots from **your** Thunder Client or Postman: GET all, GET one, filter, POST, PUT, DELETE, one 400, one 409
- [ ] CRUD screenshots from **your** browser (the `screenshots/` folder shows what to capture)
- [ ] GitHub repository (recommended)
- [ ] Deployment link (bonus)

## 7. Push to GitHub

Create an empty repository on github.com, then in the `trackguard` folder:

```powershell
git init
git add .
git commit -m "Lab 8: TrackGuard full stack REST API"
git branch -M main
git remote add origin https://github.com/YOUR-NAME/trackguard.git
git push -u origin main
```

## 8. Deploy (bonus)

1. **Database:** MongoDB Atlas. Add a database user and allow network access for your host.
2. **Backend (Render):** New Web Service from the repo. Root directory `server`, build `npm install`,
   start `npm start`. Set `MONGODB_URI` and `CORS_ORIGIN` (your frontend address). Seed once from your PC
   with `MONGODB_URI` in `.env` pointing at Atlas.
3. **Frontend (Vercel):** import the repo. Root directory `client`. Set
   `VITE_API_URL=https://YOUR-SERVICE.onrender.com/api`, then deploy. (Netlify also works.)

The API has no login, so anyone who has the deployed address can change or delete records.
Use only sample data, and never commit `.env`.

## 9. Viva notes

* **Flow:** React UI → Axios → Express → route → controller → MongoDB → JSON → React state updates.
* **CORS:** the browser blocks calls from port 5173 to port 5000 unless the server allows that origin.
* **Path vs query parameter:** `req.params` identifies a resource (`/items/TG-0001`); `req.query` narrows a list (`?severity=High`).
* **PUT vs PATCH:** PUT replaces the editable fields; PATCH changes part of a record.
* **Why routes and controllers:** routes say *which* URL, controllers say *what happens*.
* **`/stats` before `/:id`:** Express matches in order, so "stats" would otherwise be read as an id.
* **Errors:** Express 5 passes errors from async functions to `errorHandler.js`, which returns one JSON shape.
* **Duplicates:** two requests can pass the check at once, so a partial unique index in MongoDB is the final guard.
* **Safety:** only listed fields are accepted from the body; search text is escaped before building a regex.
* **useEffect and AbortController** (`useFetch.js`): refetch when filters change and ignore outdated answers.

Practise one on-spot change, for example adding a category: edit `server/models/constants.js` only,
restart the server and refresh; the dropdowns update through `/api/meta`.
