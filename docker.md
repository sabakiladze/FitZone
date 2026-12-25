# Running FitZone with Docker

Run the whole system (SQL Server, API and web UI) with one command, without installing .NET or SQL Server.

> For running without Docker see [README.md](README.md#run-locally).

## What starts

| Service | Image | Host port | Purpose |
|---|---|---|---|
| `db` | `mcr.microsoft.com/mssql/server:2022-latest` | not published | SQL Server, data kept in the `sqldata` volume |
| `api` | built from `FitZone.WebApi/Dockerfile` | `5001` | REST API |
| `web` | built from `FitZone.Web/Dockerfile` | `5000` | MVC/Razor UI, talks to the API over the internal Docker network (`http://api:8080/`) |

Inside the containers both apps listen on port `8080`; the host ports above only decide where you reach them from your machine.

## Requirements

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (or Docker Engine with the Compose plugin), running
- Nothing else: .NET and SQL Server are inside the images

## Quick start

**1. Create a `.env` file** next to `docker-compose.yml` (copy `.env.example` and fill in the values). It is ignored by git and never goes into an image.

```env
DB_PASSWORD=<SQL Server sa password>
JWT_SECRET_KEY=<random string, 32+ characters>
EMAIL_SENDER=<your Gmail address>
EMAIL_APP_PASSWORD=<Gmail app password>
```

Rules for the values:

- `DB_PASSWORD` must satisfy SQL Server's policy: at least 8 characters with upper-case, lower-case, a digit and a symbol, otherwise the `db` container will not start. Prefer letters, digits, `!` and `_`; characters such as `;`, `$`, `#`, quotes and spaces can break the connection string.
- `JWT_SECRET_KEY` must be at least 32 characters.
- Gmail app passwords may be shown with spaces; remove them.

**2. Build and start**

```bash
docker compose up -d --build
```

The first run downloads the SQL Server image and builds both apps, so it takes a few minutes. The API waits for the database to become healthy, then applies the EF Core migrations and seed data automatically (`Database.Migrate()` in `Program.cs`).

**3. Open the app**

| What | URL |
|---|---|
| Web UI | http://localhost:5000 |
| API example | http://localhost:5001/api/trainers |

The API has no page at `/` (404 is expected), and Swagger is only enabled in the `Development` environment.

### Accounts

| Role | Login | Password |
|---|---|---|
| Admin (seed data) | `admin@fitzone.local` | `Admin123!` |
| User | register in the UI | your choice |

The admin account is demo seed data. Change it before any real deployment.

### Email verification

New users must verify their email before logging in. `docker-compose.yml` sets `UseRealEmail: "true"`, so a real email is sent through Gmail using `EMAIL_SENDER` and `EMAIL_APP_PASSWORD`.

To test without Gmail, set `UseRealEmail: "false"` for the `api` service, rebuild, and read the 6-digit code from the API log:

```bash
docker compose logs api | grep "FAKE EMAIL"
```


## Data

The database lives in the `sqldata` Docker volume (`/var/opt/mssql` in the `db` container).

- It survives `stop`, `down`, rebuilds and restarts.
- `docker compose down -v` deletes it. On the next start the API creates the database again and re-applies migrations and seed data (trainers, admin).
- The volume is local to your machine. It is not part of any image, so another person who starts the project gets a fresh database built from the migrations.
- This database is separate from any SQL Server you use when running the app from Visual Studio.

## How configuration reaches the containers

In containers the apps run in the `Production` environment, so `secrets.json` (user secrets) and `appsettings.Development.json` are **not** loaded. Values come from `appsettings.json` plus the environment variables set in `docker-compose.yml`, which are filled from `.env`.

`__` (double underscore) in a variable name means one level deeper in the configuration: `JwtTokenSettings__SecretKey` is `JwtTokenSettings:SecretKey`.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `failed to connect to the docker API` | Docker Desktop is not running. Start it and wait for "Engine running". |
| `port is already allocated` | Another program uses `5000` or `5001`. Change the left number in `ports:` (for example `"5002:8080"`). |
| API returns 500, log shows error `4060` (cannot open database) | The database was not created yet or the API is an old build. Run `docker compose up -d --build`. |
| `Login failed for user 'sa'` | `DB_PASSWORD` differs from the one the volume was created with. The `sa` password is set only on first start. Fix `.env`, then `docker compose down -v` and start again (this wipes the database). |
| `db` container exits right after start | `DB_PASSWORD` does not meet SQL Server's complexity rules. |
| Build fails with `Unable to find fallback package folder 'C:\Program Files...'` | Local `obj/` folders were sent into the build. Check that `.dockerignore` exists in the repository root (not only in a project folder). |
| `DataProtection` warning in the logs | Harmless here. Keys are kept inside the container, so you must log in again after the container is recreated. |

## Project layout (Docker-related files)

```
FitZone/                       <- build context for the API
├── docker-compose.yml
├── .env                       <- your secrets (git-ignored)
├── .env.example               <- template, committed
├── .dockerignore              <- used by the API build
├── FitZone.WebApi/
│   └── Dockerfile
└── FitZone.Web/               <- build context for the web UI
    ├── Dockerfile
    └── .dockerignore          <- used by the web UI build
```

The API image is built from the repository root because `FitZone.WebApi` references `FitZone.Application`, `FitZone.Domain` and `FitZone.Infrastructure`. The web UI references no other project, so its context is only `FitZone.Web/`.

Both Dockerfiles are multi-stage: the `sdk` image restores and publishes, and only the published output is copied into the small `aspnet` runtime image, which runs as the non-root `app` user.