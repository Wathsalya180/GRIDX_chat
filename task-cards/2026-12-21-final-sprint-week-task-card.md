# GridX — Final Sprint Week Task Card
**Period:** Monday 21 December – Saturday 26 December 2026  
**Deadline:** Finish before Sunday 27 December 2026  
**Owner:** Wathsalya — 244180V  
**Role:** Web GIS Backend & Spatial Cockpit UI  
**Module:** M5 — Web GIS & Spatial Engine

> Source: the three-page PDF `DAY03GridX-task-card-Wathsalya` supplied on 21 December 2026. This is the week-level plan and extends the earlier Day 2 card.

## Week-level deliverables and dependencies

Deliver:
- Real `GET /gis/layers` and `GET /gis/assets/{asset_id}` endpoints plus tests.
- Clean frontend PR #29.
- Live GIS Cockpit UI backed by PostGIS.

Dependencies:
- Kavindu's shared `http.ts` / `apiFetch` and `types/index.ts` for frontend token wiring (scheduled Wednesday morning).
- The card states backend work is unblocked.

## Day-by-day plan

### Day 1 — Monday 21 December: GIS service and endpoints (`backend-wathsalya`)

- Pull `origin/backend-dev` into `backend-wathsalya`.
- Ensure `backend/app/models/__init__.py` has a non-empty docstring.
- Build `services/gis_service.py`, `api/v1/gis.py`, and `tests/test_gis.py`.
- Implement `GET /gis/layers` behind `get_current_user`:
  - bbox validation and HTTP 400 `INVALID_BBOX`.
  - PostGIS `ST_MakeEnvelope(..., 4326)`.
  - Rule 6 live/draft behavior: 403 for FIELD_SURVEYOR draft-layer request; 404 for unknown draft.
  - Voltage filtering applies to CONDUCTOR only.
- Attach transformer loading using `to_gis_layer_fields()` from `services/admd.py`.
- Never emit `current_load_kva`.
- Omit meters without geometry; switches without geometry fall back to pole point.
- Implement `GET /gis/assets/{asset_id}` per API §7.2:
  - UUID or code lookup across seven asset tables.
  - Return telemetry including `unbalance_pct`, specifications, loading via `to_gis_detail_dict()`, and warnings.
  - FIELD_SURVEYOR gets 404 for draft assets.
- Test expectations: 16 seed features; 11kV gives 15; invalid bbox gives 400; FIELD_SURVEYOR + draft_id gives 403; DT-0482 has 22.0 kVA, 13.8%, NORMAL and `unbalance_pct: 3.5`.

**Done when:** `GET /gis/layers` and `GET /gis/assets/DT-0482` pass pytest and match API §§7.1–7.2.

### Day 2 — Tuesday 22 December: merge backend PR and clean frontend PR #29

- Open/merge `backend-wathsalya -> backend-dev` after `tests/test_gis.py` passes.
- Frontend PR #29: `Wathsalya -> dev`; pull `origin/dev`.
- Preserve shared SVG icons in `GisMap.tsx`; this weekly card names commit `09b8690` (the earlier Day 2 card names `0968690`; verify the actual commit rather than silently choosing one).
- Split `GisCockpit.tsx` and `GisMap.tsx` through `gisHelpers.ts`; each component below 450 lines.
- Stop mixing mock IDs and backend UUIDs in search and KPIs.
- Run `npm run build` and merge PR #29 into `dev`.

**Done when:** backend `/gis/*` is merged into `backend-dev` and cleaned PR #29 is merged into `dev`.

### Day 3 — Wednesday 23 December: wire GIS map layers to live backend

- Pull `dev` to obtain shared `http.ts` / `apiFetch`, updated Transformer types, and `VITE_MOCK_MODE` gating.
- Wire `GisCockpit` / `GisMap` layer fetching to `GET /api/v1/gis/layers` through `apiFetch` with Bearer token.
- Wire voltage filters and colors:
  - 33kV: `#DC2626`
  - 11kV: `#D97706`
  - 400V_LV: `#0D9488`
- Send bbox viewport query parameters.
- Verify ADMD badges (NORMAL / HIGH_LOAD / OVERLOADED) render from `dynamic_admd_load_kva` and `utilization_pct`.

**Done when:** map renders all 16 Katubedda seed features directly from PostGIS via Docker backend.

### Day 4 — Thursday 24 December: asset inspector, search, and draft toggle

- Wire Asset Inspector drawer/panel to `GET /api/v1/gis/assets/{asset_id}` on feature click.
- Display transformer telemetry: `oil_temp_celsius`, `phase_unbalance_pct`, `power_factor`; specifications; ADMD loading; and rule warnings.
- Wire global asset search by code or UUID.
- Add engineer-only `draft_id` layer toggle; hide it for FIELD_SURVEYOR.

**Done when:** clicking DT-0482, P-103, ABS-03, or MTR-901 shows live backend asset details and telemetry.

### Day 5 — Friday 25 December: cross-module GIS verification and polish

- Verify newly synced poles/transformers from M2 and promoted planning drafts from M1 appear immediately on the GIS map.
- Verify mock fallback activates only when `VITE_MOCK_MODE=true`.
- Verify clean error banners when backend is stopped.
- Run `npm test` and `npm run build`.
- Keep every GIS component below 450 lines; merge `Wathsalya -> dev`.

**Done when:** GIS Cockpit reflects M1 promotions and M2 synced assets.

### Day 6 — Saturday 26 December: final QA and demo walkthrough

- Run backend GIS tests:
  ```powershell
  docker compose exec backend python -m pytest tests/test_gis.py -v
  ```
- Run frontend tests/build from `frontend-web`:
  ```powershell
  npm test
  npm run build
  ```
- Test map pan/zoom, layer toggles, asset search, and DT-0482 inspector on a fresh Docker seed.
- Confirm clean Git status and zero unmerged changes on `Wathsalya` / `backend-wathsalya`.

**Done when:** M5 is fully verified and ready for Sunday's deadline.

## Week checkpoints

| Target | Checkpoint / deliverable | Owners |
|---|---|---|
| Mon 21 AM | CP4: PR #41 (`/auth/*`) merged to `backend-dev` and synced to `dev`; Docker image updated | Hasindu, Kavindu |
| Mon 21 EOD | CP5a: `/gis/layers`, `/gis/assets/{id}`, `/rules/*`, `/analytics/*`, planning drafts create/list/read | Wathsalya, Hasindu, Kavindu, Sasmi |
| Tue 22 EOD | CP5b/6: `/sync/*`, planning draft PUT/DELETE/submit/promote/reject workflow, PR #26/#28/#29 clean | Kavindu, Sasmi, Wathsalya, Gimhana |
| Wed 23 EOD | CP7: shared `http.ts` (`apiFetch`), types and `VITE_MOCK_MODE` in `dev`; primary UI reads wired | Kavindu + all |
| Thu 24 EOD | CP8: full interactive UI and Mobile Sync Now wired to Docker backend | All five members |
| Fri 25 EOD | CP9: cross-module E2E flows verified; zero Rule 5/CI violations; bugs fixed | All five members |
| Sat 26 EOD | CP10: regression pass (pytest, npm test/build, flutter test), `dev -> main` merge, demo ready | All five members |

## Daily verification commands

From repository root:
```powershell
docker compose up -d
docker compose exec backend python -m pytest -v
```

From `frontend-web/`:
```powershell
npm test
npm run build
```

## Non-negotiable ground rules

- SSOT: read `docs/agent.md` §2 (six domain rules) and `docs/API_Documentation_GRIDX.md` before coding.
- Branch isolation: backend-`<name>` targets `backend-dev` and changes only `backend/`; frontend/mobile branches target `dev`. Never merge `dev` into a `backend-*` branch.
- Shared paths requiring Kavindu's approval: `main.py`, `core/`, `db/`, `migrations/`, Dockerfile, `docker-compose*.yml`, `services/api.ts`, `services/http.ts`, `types/`, and `docs/`.
- Code quality: no zero-byte files under `backend/app/`; one-line docstring in every `__init__.py`; parameterized SQL only; errors via `ApiError`; roles via `require_roles(...)`; components below approximately 450 lines.
- Rule 5 and Rule 6: never store or emit `current_load_kva`; use `dynamic_admd_load_kva`. Always isolate drafts with `is_draft = FALSE OR draft_id = :D`.

## Seeded development accounts (local development only)

| Email | Role | Username | Password |
|---|---|---|---|
| admin@gridx.ceb.lk | SUPER_ADMIN | hasindu_admin | password123 |
| engineer@gridx.ceb.lk | AREA_ENGINEER | kavindu_engineer | password123 |
| surveyor@gridx.ceb.lk | FIELD_SURVEYOR | gimhana_surveyor | password123 |

Do not use these development credentials outside the local development environment.

## Notes and ambiguities to verify

- The earlier 18 December Day 2 card references shared SVG icon commit `0968690`; this 21–26 December weekly card references `09b8690`. Treat this as a source discrepancy and verify the actual repository history before rebasing or cherry-picking.
- The weekly card calls Wednesday's shared `http.ts`, `apiFetch`, types and `VITE_MOCK_MODE` a dependency. Do not modify shared paths without Kavindu's approval.
- The Day 3 weekly card specifies `phase_unbalance_pct` for the frontend inspector, while the earlier backend task card/API test names `unbalance_pct`. Confirm the agreed API field naming from the current API documentation and team types before wiring the UI.
- A task card's target date is not evidence of completion. Check GitHub PR state, branch history, tests, and actual UI behavior before marking a task done.

## Related task card

- [Backend Day 2 — 18 December 2026](2026-12-18-backend-day-2-task-card.md)
