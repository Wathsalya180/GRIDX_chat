# GridX Session Notes — 2026-12-21

## Session purpose

Continue Backend Module M5 (Web GIS & Spatial Engine), review the GIS service/API/tests, prepare the database integration environment, and record all progress since the 2026-12-18 documentation update.

## Repositories and working context

- Main project: `Night0wls/gridX`
- Local project path: `D:\Uni_Sem04\Software_Project\gridX`
- Documentation archive: `Wathsalya180/GRIDX_chat`
- Active local branch: `backend-wathsalya`
- Backend integration target: `backend-dev` (not frontend `dev`)
- Backend Python environment: `backend\.venv` using Python 3.12.10.
- Continue one command/action at a time; inspect output before proceeding.
- Do not commit or push GridX application changes without the user's explicit confirmation.

## Task scope from project leader Kavindu

The current backend task card asks for:

1. Synchronize the personal backend branch with latest `origin/backend-dev`.
2. Implement `backend/app/services/gis_service.py`.
3. Implement authenticated `GET /api/v1/gis/layers` in `backend/app/api/v1/gis.py`.
4. Add `backend/tests/test_gis.py` with database integration coverage for:
   - 16 seeded GIS features.
   - `voltage=11kV` returning 15 features.
   - Invalid bbox returning HTTP 400 / `INVALID_BBOX`.
   - `FIELD_SURVEYOR` draft request returning HTTP 403.
   - Dynamic transformer loading with no stored load column.
5. Add non-empty `backend/app/models/__init__.py`.
6. Integrate Checkpoint 3 ADMD loading through `to_gis_layer_fields()`.

The task also includes a separate frontend PR cleanup, but this session stayed focused on backend M5 and database setup. Do not start frontend cleanup unless requested.

## Work completed

### 1. Synchronized `backend-wathsalya` with `backend-dev`

The user stashed in-progress M5 work before synchronizing:

```powershell
git stash push -u -m "WIP: M5 GIS backend before backend-dev sync"
git fetch origin
git merge origin/backend-dev
git stash pop
```

- The merge of `origin/backend-dev` was a fast-forward to commit `9032248`.
- The stash restored the GIS edits without conflicts.
- The stash was successfully dropped by Git after restoration; do not pop it again.
- The merge included the shared ADMD service and database test fixtures, including `backend/app/services/admd.py` and `backend/tests/conftest.py`.
- No push was performed.

The six commits currently ahead of `origin/backend-wathsalya` were inspected with `git log --oneline origin/backend-wathsalya..HEAD`:

- `9032248` — merge PR #44 from backend-kavindu; also the current `origin/backend-dev` head.
- `da8330d` — Checkpoint 3 shared test fixture and dynamic ADMD service.
- `0ba4184` — merge remote-tracking backend-dev into backend-kavindu.
- `b4d86b4` — merge PR #43 from backend-kavindu.
- `b585bc7` — merge PR #40 from backend-wathsalya.
- `6cd2d6e` — Docker-first backend setup.

These six commits are local branch history to publish with the feature branch when ready. They were not pushed to `backend-dev` by this session.

### 2. GIS service implementation

The user provided the complete contents of `backend/app/services/gis_service.py` for review.

The service implements:

- Bbox parsing and validation, including finite numeric values, geographic coordinate limits, and min/max ordering.
- Invalid bbox errors as HTTP 400 with `INVALID_BBOX`.
- Draft resolution and role restrictions; `FIELD_SURVEYOR` is denied draft-layer requests with HTTP 403 / `RBAC_PERMISSION_DENIED`.
- Live/draft filtering.
- PostGIS envelope construction using SRID 4326.
- Fetching the seven supported network asset types: SUBSTATION, FEEDER, POLE, TRANSFORMER, CONDUCTOR, SWITCH, and METER.
- Optional conductor voltage filtering.
- Dynamic transformer loading through `get_transformer_loading_map()` from `app.services.admd`, applying `TransformerLoading.to_gis_layer_fields()` when a matching loading result exists.
- GeoJSON FeatureCollection assembly and metadata.

Static review did not identify a definite implementation defect. Runtime verification against PostGIS remains pending.

Review note to retain: the current voltage filter is applied to conductor records, which matches the current 16-feature seed expectation (15 results for 11kV after excluding the one 400V_LV conductor). Confirm against the API contract if this interpretation is questioned. Bbox filtering currently uses PostGIS geometry bounding-box intersection (`&&`).

### 3. GIS API route reviewed

Current `backend/app/api/v1/gis.py`:

- Defines router prefix `/gis`.
- Registers `GET /layers` with `GeoJSONFeatureCollection` response model.
- Injects `get_db` and authenticated `get_current_user`.
- Passes `bbox`, `voltage`, and `draft_id` to `get_gis_layers()`.

The route is intentionally thin and delegates GIS logic to the service. Static review found it correctly wired.

### 4. Model package exports added

Created `backend/app/models/__init__.py` with imports and `__all__` exports for the seven network models:

- Conductor
- Feeder
- Meter
- Pole
- Substation
- Switch
- Transformer

The user showed the full file; it is correctly populated.

### 5. GIS integration tests added

Created `backend/tests/test_gis.py` with database integration tests covering:

- All 16 seeded features and all seven asset types.
- 11kV filter returning 15 features and three 11kV conductor features.
- Invalid bbox returning HTTP 400 / `INVALID_BBOX`.
- FIELD_SURVEYOR draft access denied with HTTP 403 / `RBAC_PERMISSION_DENIED`.
- Dynamic ADMD properties for transformer DT-0482:
  - 3 connected customers.
  - 22.0 kVA dynamic ADMD load.
  - 13.8% utilization.
  - `NORMAL` load status.
- ORM metadata check ensuring dynamic loading fields are not stored as Transformer columns.

The tests create JWTs directly using the test app's configured secret and seeded user IDs. This is appropriate because the current auth router does not expose a login endpoint; `get_current_user` still validates the token and resolves the actual database user/role.

### 6. Updated app-mode test expectation

Updated `backend/tests/test_app_modes.py`:

- Database mode now expects `/api/v1/gis/layers` to be registered.
- The real GIS route belongs to the database API router.
- Mock fixture endpoints remain unavailable in database mode.

The targeted test command passed:

```powershell
.\backend\.venv\Scripts\python.exe -m pytest .\backend\tests\test_app_modes.py -v
```

Result: **10 passed, 1 warning**.

### 7. Test and static-check results

Previously run after the GIS test file was added:

```powershell
.\backend\.venv\Scripts\python.exe -m pytest .\backend\tests -v
```

Result: **18 passed, 10 skipped, 0 failed** (3 warnings).

The skipped tests include database integration tests because `TEST_DATABASE_URL` was not configured. Therefore, the GIS DB integration assertions have not yet been exercised against a live PostGIS database.

Also completed:

```powershell
.\backend\.venv\Scripts\python.exe -m py_compile .\backend\app\services\gis_service.py
git diff --check
```

Both completed without errors/output. Compilation confirms syntax only, not database runtime behavior.

The warnings included a Starlette/httpx TestClient deprecation and existing `datetime.utcnow()` deprecations; these did not fail tests.

## Database and Docker setup

### 1. Confirmed project database configuration

- GridX uses PostgreSQL with PostGIS.
- Main Compose image: `postgis/postgis:16-3.4-alpine`.
- Compose services: `db` and `backend`.
- The development Compose configuration sets `TEST_DATABASE_URL` to a separate `gridx_test` database.
- The shared project setup is intended to run database integration tests against the dedicated test database, not the developer database.

The user's local Windows PostgreSQL 18 service is running on port 5432, but its installed extensions do not include PostGIS. The local PostgreSQL instance has no confirmed GridX `gridx_db` or `gridx_test` databases. Do not point GridX tests at the user's unrelated `devbridge` database or other existing databases.

### 2. Docker Desktop installed and WSL 2 verified

The user selected:

- Per-user Docker Desktop installation.
- WSL 2 backend (recommended for this Windows development setup).

The installer initially reported that Virtual Machine Platform was not enabled. The user ran `wsl --install` in an elevated PowerShell and restarted as required.

Verified WSL:

```text
WSL version: 3.0.5.0
Kernel version: 6.18.58.1-1
Windows version: 10.0.26300.10251
```

Verified Windows feature from Administrator PowerShell:

```text
FeatureName: VirtualMachinePlatform
State: Enabled
```

Docker CLI and Compose are installed:

- Docker Engine client/server version 29.10.2.
- Docker Compose 5.8.1.
- Docker Desktop 4.103.0.
- Docker context: `desktop-linux`.
- Docker server reports Linux on WSL2 kernel 6.18.58.1.
- Docker Desktop VM memory shown by `docker info`: approximately 3.632 GiB.

The first `docker info` attempt could not connect because the Linux engine was not yet started. After Docker Desktop started, a subsequent `docker info` succeeded and returned server information. Docker currently reports zero containers and zero images before the GridX PostGIS pull.

### 3. GridX PostGIS image pulled, but container could not bind port 5432

From the GridX project root, `docker compose config --services` returned:

```text
db
backend
```

The user ran:

```powershell
docker compose up -d db
```

Docker successfully pulled all layers of `postgis/postgis:16-3.4-alpine` and created:

- Docker volume `gridx_gridx_pgdata`.
- Docker network `gridx_default`.

Container `gridx-postgis` failed to start because the Compose file attempted to bind host `127.0.0.1:5432`, which is unavailable/reserved on this Windows machine:

```text
ports are not available: exposing port TCP 127.0.0.1:5432
bind: An attempt was made to access a socket in a way forbidden by its access permissions
```

The shared `docker-compose.yml` currently has:

```yaml
- "${POSTGRES_BIND_HOST:-127.0.0.1}:5432:5432"
```

The internal PostgreSQL container port should remain 5432. The desired local host port is 5433 so the existing Windows PostgreSQL 18 service remains untouched.

Important collaboration decision: **do not edit the shared `docker-compose.yml` just to accommodate this one laptop**, because that could affect all team members.

The user created a project-root `.env` containing:

```env
POSTGRES_BIND_PORT=5433
```

However, this variable is not currently referenced by the shared Compose port mapping, so it has no effect yet. Do not claim that the port conflict is fixed.

The project root `.gitignore` was inspected and contains:

```gitignore
.env
```

Therefore the local root `.env` is ignored by Git. The user's separate `backend/.env` contains a SECRET_KEY only; do not overwrite it or expose its value.

### 4. Agreed next Docker action

Use a **local-only Compose override** (or another local-only Compose configuration) to map host port 5433 to container port 5432, without changing the shared Compose file.

Before starting the container again:
- Inspect the existing Compose files and current container state.
- Ensure the local override does not accidentally retain both host port 5432 and 5433 mappings.
- Keep local-only override files out of Git (use a local ignore mechanism rather than editing shared project ignore rules unless the user approves).
- Validate the resolved Compose configuration first.
- Start only the `db` service, not the backend, to conserve memory on the user's 8 GB laptop.
- Confirm PostGIS readiness and then configure/run migrations and integration tests against the separate `gridx_test` database.
- Never use or alter the user's Windows PostgreSQL 18 databases.

## Current Git working tree (latest observed)

Latest command:

```powershell
git status
```

Output showed:

```text
On branch backend-wathsalya
Your branch is ahead of 'origin/backend-wathsalya' by 6 commits.

Changes not staged for commit:
  modified: backend/app/api/v1/gis.py
  modified: backend/tests/test_app_modes.py

Untracked files:
  backend/app/models/__init__.py
  backend/app/services/gis_service.py
  backend/tests/test_gis.py
```

These are the five expected M5 application files. Nothing was staged, committed, or pushed in this session.

The user asked whether the task card could be pushed. We agreed to complete PostGIS database integration testing first, then review the staged changes and push only to `backend-wathsalya`. Do not push directly to `backend-dev`.

The six commits already ahead of `origin/backend-wathsalya` should be published with the feature branch when the user explicitly approves the push. They include the latest backend-dev integration at `9032248`.

## Decisions and constraints to preserve

- Backend integration branch is `backend-dev`, not frontend `dev`.
- Keep all M5 work on `backend-wathsalya` until the team reviews/merges it.
- Do not push application code until the PostGIS integration tests have been run and the user confirms readiness.
- Do not modify shared Compose configuration only to change one developer's host port.
- Keep the user's Windows PostgreSQL 18 installation and its databases untouched.
- Use the dedicated `gridx_test` database for integration tests.
- Start only the Docker database service while testing to reduce RAM use.
- Continue giving one PowerShell command at a time and wait for output.
- Explain commands simply; do not assume the user knows Docker, Compose, WSL, or database setup.
- Do not commit or push without explicit user approval.

## Exact next step

Continue with the local-only Compose port override:

1. Inspect the current Compose configuration and container state.
2. Create/validate a local override that binds `127.0.0.1:5433` on the Windows host to port `5432` inside the PostGIS container, without changing the shared `docker-compose.yml`.
3. Start only `db` and verify readiness.
4. Ensure the separate `gridx_test` database exists and PostGIS migrations can run safely.
5. Run the GIS integration tests and the full backend test suite.
6. Only after successful review, stage the five M5 files, commit, and push to `backend-wathsalya` with the user's approval.
