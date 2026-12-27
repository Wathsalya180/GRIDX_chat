# GridX Session Notes — 2026-12-27

## Session purpose

Record final-sprint regression results and manual GIS acceptance checks completed after the 26 December frontend work. This note records only results actually observed in the conversation; remaining checks are explicitly listed as pending.

## Repositories and working context

- Main application: `Night0wls/gridX`
- Documentation archive: `Wathsalya180/GRIDX_chat`
- Local project root: `D:\\Uni_Sem04\\Software_Project\\gridX`
- Frontend working branch previously confirmed: `Wathsalya`; verify current branch and PR state before further Git operations.
- Continue one PowerShell command/action at a time and inspect output before proceeding.
- This update changes documentation only; it does not change GridX application code or merge any application PR.

## Automated regression results

### Frontend

Run from `frontend-web/`:

- `npm test`: **217 passed, 0 failed**. TypeScript `tsc --noEmit` completed successfully before the Node test suite.
- `npm run build`: **successful**. Vite produced the production bundle. It reported a non-blocking large-chunk warning (main JavaScript chunk approximately 1.62 MB / 453 KB gzip).
- `npm run lint`: **0 errors, 24 warnings**. Warnings include existing setState-in-effect warnings in GIS and other modules, plus an unused type import in `useGisMap.ts`. These warnings were not treated as test failures and were not all addressed in this session.

### Backend

- `pytest tests/test_gis.py -v`: **6 passed, 0 failed**.
- Full backend pytest suite: **175 passed, 1 skipped, 0 failed**, with 3 non-failing deprecation warnings.
- The GIS test run covered the 16 seeded GIS features, voltage filtering (11kV result count 15), invalid bbox response (400), FIELD_SURVEYOR draft denial (403), transformer ADMD loading/no stored `current_load_kva`, and transformer asset details.
- Backend was started locally with `uvicorn app.main:app --reload --host 127.0.0.1 --port 8000`; Swagger showed both GIS endpoints:
  - `GET /api/v1/gis/layers`
  - `GET /api/v1/gis/assets/{asset_id}`

## Manual GIS browser verification

The user opened the live GIS Cockpit and confirmed the live Katubedda network display:

- Network title: Katubedda Grid Substation.
- Live GIS data indicator visible.
- Total: **16 assets**.
- Layer inventory: 1 substation, 1 feeder, 5 poles, 4 conductors, 1 transformer, 1 switch, and 3 meters.
- The map displayed the network around P-101 through P-105.

### Asset Inspector acceptance

The user inspected the following live asset records:

1. **DT-0482** — transformer, 160 kVA; dynamic ADMD load 22 kVA; utilization approximately 13.8% (shown as 14%); status NORMAL; 3 connected meters; phase unbalance 3.5%.
2. **P-103** — pole record resolved with the expected pole UUID and feeder association.
3. **ABS-03** — switch record resolved with pole association to P-103, AIR_BREAK_SWITCH type, 400 A rated current, and CLOSED normal/current state.
4. **MTR-901** — meter record resolved with transformer association to DT-0482, account/customer/tariff information, 5 kVA contract demand, energized=true, critical=false.

### ABS-03 map visibility issue

- The user reported that ABS-03 was not visually distinguishable at P-103.
- The issue was subsequently confirmed by the user as **fixed**.
- Record this as resolved; do not reopen unless it reappears.

### Global asset search

- Searching by asset code `ABS-03` displayed the correct asset and focused the map on its associated location at P-103.
- Searching by UUID `50000000-0000-0000-0000-000000000001` returned the ABS-03 inspector with the expected SWITCH type, code, P-103 pole ID, AIR_BREAK_SWITCH type, 400 A rating, and CLOSED state.
- DT-0482 search/inspector had already been checked in the preceding verification session; it was not repeated in this session.

## Current status against Task Card 03

### Verified in this session or immediately preceding checks

- Backend GIS layer and asset-detail endpoints and their GIS tests.
- Full backend test suite.
- Frontend automated tests and production build.
- Live GIS layer inventory with 16 Katubedda seed features.
- Asset Inspector examples DT-0482, P-103, ABS-03, and MTR-901.
- ABS-03 map visibility issue fixed.
- Global search by asset code and UUID for ABS-03; DT-0482 search was previously verified.

### Still pending / not yet confirmed

- Manual browser acceptance of the 33kV, 11kV, and 400V_LV voltage filter controls. The next interactive check was started with 11kV, but no result has yet been reported.
- Engineer-only draft selector and FIELD_SURVEYOR browser behavior.
- M1 planning-draft promotion and M2 field-sync assets appearing on the map.
- Manual backend-stopped error-banner/retry behavior.
- Final pan/zoom and all-layer-toggle walkthrough on a fresh seed.
- Current Git working-tree state, branch heads, PR review/merge state, and Flutter regression were not rechecked in this session.

## Next step

Continue the browser acceptance checklist with the 11kV voltage filter first. Record the observed result before marking it passed, then test 33kV and 400V_LV. After that, complete draft-role and M1/M2 integration checks, then recheck Git/PR state and any remaining final regression items.
