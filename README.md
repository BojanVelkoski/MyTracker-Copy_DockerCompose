# MyTracker — личен дневник

Spring Boot (Maven) + PostgreSQL backend, React (Vite) frontend.

## Run with Docker Compose

```
docker compose up -d --build
```

Open http://localhost:3000

`docker-compose.yml` starts three services on one network:

| Service | What it is | Port on the host |
|---|---|---|
| `postgres` | PostgreSQL 17, data kept in the volume `mytracker-data` | 5432 (localhost only, for development) |
| `backend` | Spring Boot, built from `Dockerfile`; starts once the database is healthy | none |
| `frontend` | nginx with the built React app, built from `frontend/Dockerfile`; forwards `/api` to `backend` | 3000 |

- Status and logs: `docker compose ps`, `docker compose logs -f backend`
- Stop: `docker compose down` (the data stays; `docker compose down -v` deletes it too)
- The database name, user and password are read from `.env` (not in Git). Set your own password there before the first start.

## Run for development

1. Database only: `docker compose up -d postgres` (port 5432, db/user/password from `.env`).
   The backend defaults to `mytracker` for all three; if `.env` differs, set the same values in the IntelliJ run configuration.
   Other database: set `DB_URL`, `DB_USER`, `DB_PASSWORD`.
2. Backend: run `MyTrackerApplication` in IntelliJ (JDK 21), or `mvnw spring-boot:run`. Runs on http://localhost:8080
3. Frontend while developing: `cd frontend`, `npm install`, `npm run dev`, then open http://localhost:5173
   (calls to `/api` go to the backend).
   `npm run build` writes the app into `src/main/resources/static`, so the backend serves it on :8080 as well.

## Backend layers

- `domain`: entities with their business rules (`model`), repositories (`repository`), business exceptions (`exception`).
- `application`: services with the use cases and transactions (`service`), records for input and output (`dto`).
- `web`: thin REST controllers (`controller`), session check (`security`), exception → HTTP mapping (`ErrorHandler`).

## API

| | |
|---|---|
| `POST /api/auth/register`, `/login`, `/logout`, `GET /api/auth/me` | session in an HttpOnly cookie |
| `GET /api/days` | dates that have content, newest first |
| `GET/PUT /api/days/{yyyy-mm-dd}` | notes, meals, supplements of a day |
| `GET /api/days/summary?year=&month=` | month summary, built fresh on every call |
| `POST /api/images` (multipart `files`, `date` / `folderId` / `notebook`) | upload pictures |
| `GET /api/images?date=`, `GET /api/images/notebook`, `GET /api/images/{id}/raw` | list / load pictures |
| `PUT /api/images/{id}/move`, `DELETE /api/images/{id}` | move to a folder / delete |
| `GET/POST /api/nodes`, `GET/PUT/DELETE /api/nodes/{id}` | notebook folders and files |
