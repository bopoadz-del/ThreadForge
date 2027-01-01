# ThreadForge

ThreadForge reads a P&ID (DEXPI/Proteus-shaped XML) and produces a topology graph, pipe routes, piping documents, work packages and a 4D schedule. **This repository was replaced on 24 December 2026 by [epc-mep-monorepo](https://github.com/bopoadz-del/epc-mep-monorepo), where ThreadForge lives in `packages/threadforge`. It is no longer worked on here.**

## Status

**Replaced.** Checked on 1 January 2027 at commit `a5e235a`.

- **Last commit**: 8 September 2026. It changed how the CI tags the published container image.
- **CI**: the last run on `main` (8 September 2026) passed. In that workflow the acceptance step may fail without failing the run, so a green run does not prove that every acceptance check passed.
- **Release**: v2.0.0, with a wheel, an SBOM and an acceptance table.
- **Deployment**: `render.yaml` describes a Render service, but this repository names no live address.
- Fixes made after the move are only in the successor. One fault that remains here: a nozzle that is not on the 0.5 m routing grid gets a slanted first or last pipe, while the PCF writes 90 degrees for every bend. An engineer has to check the output.
- Isometrics are marked "heuristic, not for construction", and the PCF is not certified by Autodesk ISOGEN.

## REAL vs STUB

| Capability | Status | Notes |
|---|---|---|
| DEXPI/Proteus-shaped XML parse | **REAL** | Lite + rich + TrainingTestCases; XSD via xmlschema |
| Topology graph | **REAL** | Tags / lines / from-to / BL |
| A* routing + clash | **REAL** | Capsule math; IFC-in AABB |
| PCF writer | **REAL** | Contiguous PIPE/ELBOW; ISOGEN cert WALL |
| Iso SVG/PDF + GA | **REAL** | 30° heuristic — not ISOGEN stamped |
| Hydrotest B31.3 345.4.2 | **REAL** | Capped by B16.5 Table 2-1.1 |
| AWP IWP release + XER/MSPDI | **REAL** | Vendored MSPDI XSD |
| FastAPI + MCP + Alembic registry | **REAL** | SQLite+Postgres; RBAC 3 roles |
| Vendor DEXPI extensions / live APIs | **WALL** | See WALLS.md |
| Web 3D viewer / Gantt UI | **OUT OF SCOPE** | Data + tools only |

## Package layout

- `src/threadforge/`: the package. `tests/`, `fixtures/` and `alembic/` sit beside it.
- `docs/tools.md`: the agent tools. `WALLS.md`: what it cannot do, and why.
- `scripts/`: `acceptance.py` runs the acceptance checks; `gen_docs.py` writes `docs/tools.md` and the table above, which is AUTO-GENERATED from `src/threadforge/capabilities.py`.

## Install, run and test

Python 3.10 or newer (CI uses 3.12). From the repository root:

```bash
pip install -e ".[dev,ifc,dxf,xsd,server,pdf,db]"
python demos/run_demo.py                      # writes under output/
threadforge ingest && threadforge query --summary
TF_POSTGRES_URL=postgresql+psycopg://<user>:<password>@localhost:5432/<database> pytest -q
```

For the HTTP API, set `TF_API_TOKENS` to your own `role:token:access` pairs first, then run
`uvicorn threadforge.server:create_app --factory`. It has not been reviewed for public exposure.

## License

MIT. See `LICENSE`. The DEXPI fixtures under `fixtures/public/dexpi13/` have their own licence file.
