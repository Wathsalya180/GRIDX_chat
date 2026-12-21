# GridX — Backend Day 2 Task Card
**Date:** 18 December 2026  
**Owner:** Wathsalya — 244180V  
**Module:** M5 — Web GIS & Spatial Engine  
**Scope:** Web GIS endpoints and frontend GIS cleanup

> This is the archived Day 2 task card as supplied in the GridX conversation. Preserve it as a source of requirements; later task cards may extend or supersede its schedule.

## Context and dependency
- PR #40 was merged.
- Checkpoint 3 (`services/admd.py` and `tests/conftest.py`) was available in `backend-dev`.
- The card said the backend was unblocked and required real `GET /gis/layers`, `GET /gis/assets/{asset_id}`, tests, and a cleaned/rebased frontend PR #29.

## Backend deliverables

1. Pull latest `origin/backend-dev` into `backend-wathsalya`.
2. Ensure `backend/app/models/__init__.py` has a non-empty docstring.
3. Implement `backend/app/services/gis_service.py` and authenticated `GET /api/v1/gis/layers`:
   - Validate bbox; invalid/out-of-range coordinates or min >= max return HTTP 400 with `INVALID_BBOX`.
   - Apply PostGIS spatial filter using `geom && ST_MakeEnvelope(..., 4326)`.
   - Rule 6: no `draft_id` means live assets only; when `draft_id` is supplied, return live assets plus that draft.
   - `FIELD_SURVEYOR` requesting draft layers receives 403 `RBAC_PERMISSION_DENIED`.
   - Unknown draft ID/code returns 404.
   - Voltage filtering applies to CONDUCTOR features only.
   - Attach transformer loading via `get_transformer_loading_map()` and `to_gis_layer_fields()` from `services/admd.py`.
   - Never emit `current_load_kva`.
   - Omit meters without geometry.
   - If a switch has no geometry, use its pole point as fallback geometry.
4. Implement `GET /api/v1/gis/assets/{asset_id}` (API documentation §7.2):
   - Accept UUID or asset code.
   - Resolve across tables in this order: substation → feeder → pole → conductor → switch → transformer → meter.
   - Return telemetry (including `unbalance_pct`), specifications, and transformer loading from `to_gis_detail_dict()`.
   - Include transformer warnings using `max_phase_unbalance_pct`.
   - A FIELD_SURVEYOR must receive 404 when attempting to access a draft asset.
5. Add/update `backend/tests/test_gis.py`:
   - Seeded layer response contains 16 features.
   - `voltage=11kV` returns 15 features.
   - Invalid bbox returns 400.
   - FIELD_SURVEYOR plus `draft_id` returns 403.
   - DT-0482 detail/loading checks: 22.0 kVA, 13.8%, NORMAL, and `unbalance_pct: 3.5`.

**Backend done when:** `GET /gis/layers` and `GET /gis/assets/DT-0482` pass pytest and match API §§7.1–7.2.

## Frontend PR #29 deliverables

- Frontend branch: `Wathsalya`; target branch: `dev`.
- Rebase/merge latest `dev` locally and preserve the shared SVG icons in `GisMap.tsx` (the card references commit `0968690`).
- Split `GisCockpit.tsx` (994 lines) and `GisMap.tsx` (711 lines) using `gisHelpers.ts`, keeping each component below approximately 450 lines.
- Stop mixing mock IDs with backend UUIDs in search and KPI logic.
- Run `npm run build`.
- Merge the cleaned PR #29 into `dev`.

**Frontend done when:** backend GIS endpoints are in `backend-dev` and cleaned PR #29 is merged into `dev`.

## Day 2 start and verification commands

Backend:
```powershell
git checkout backend-wathsalya
git pull origin backend-dev
docker compose up -d
docker compose exec backend python -m pytest -v
```

Frontend:
```powershell
git checkout Wathsalya
git pull origin dev
cd frontend-web
npm run build
```

## Ground rules recorded on the card

- Read `docs/agent.md` §2 and `docs/API_Documentation_GRIDX.md` before coding.
- Backend branches `backend-<name>` target `backend-dev`; frontend/mobile branches target `dev`.
- Never merge `dev` into a `backend-*` branch.
- Shared paths requiring Kavindu's approval: `main.py`, `core/config.py`, `core/errors.py`, `db/`, `migrations/`, Dockerfile, `.env.example`, `docker-compose*.yml`, `frontend-web/src/services/api.ts`, and `docs/`.
- No zero-byte files under `backend/app`; every `__init__.py` needs a one-line docstring.
- Use parameterized SQL, `ApiError` for errors, and `require_roles(...)` for role checks.
- Keep frontend components below approximately 450 lines.
- End-of-day update: state done / blocked / next.
- Day 3 preview: frontend GIS must send Bearer tokens through shared `http.ts` and gate mock fallback behind `VITE_MOCK_MODE`.

## Important status distinction

This card describes intended work, not proof that every item was completed. Check the dated session notes and actual GitHub branch/PR state before marking any item done.
