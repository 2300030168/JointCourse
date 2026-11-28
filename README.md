
# Explainable Timetabling Prototype

Working prototype for **KLCAP-2026-00046 - Joint Course Timetabling and Student Sectioning with Explainable Conflict Repair**.

It demonstrates the connected flow required by the project brief: load or import data, validate it, generate a deterministic hard-feasible timetable, allocate students, explain conflicts, preview what-if changes, apply a safe repair, compare immutable versions, and inspect evaluation evidence.

## Technology

- Frontend: React, Vite, JavaScript, React Router, plain CSS
- Backend: Python FastAPI, SQLAlchemy, Pydantic
- Database: SQLite
- Solver: Deterministic greedy construction with bounded conflict-aware repair
- Tests: pytest, Vitest, React Testing Library

## Quick Start on Windows

Prerequisites: Python 3.11 or newer and Node.js 20 or newer.

1. Double-click `scripts/run-backend.bat` or run it in Command Prompt.
2. In a second terminal, run `scripts/run-frontend.bat`.
3. Open [http://localhost:5173](http://localhost:5173).
4. API documentation is available at [http://localhost:8000/docs](http://localhost:8000/docs).

The first launch installs the required Python and Node packages automatically.

## Quick Start on Linux or macOS

```bash
chmod +x scripts/*.sh
./scripts/run-backend.sh
```

In another terminal:

```bash
./scripts/run-frontend.sh
```

## Demonstration Flow

1. Open **Data** and select **Load sample dataset**.
2. Confirm the dataset contains 6 courses, 12 classes, 4 rooms, 5 faculty, 24 students, and 96 requests.
3. Open **Generate**, keep seed `42`, and select **Generate timetable**.
4. Open **Timetable** to inspect the responsive weekly view.
5. Open **Conflicts** and review the explained CS301 overlap.
6. Select **Find repair options** to see the before/after KPI comparison.
7. Apply the validated repair. This creates a new accepted version without changing the parent.
8. Open **Versions** to compare or restore historical schedules.
9. Open **Evaluation** to inspect feasibility, weighted cost, utilization, and fairness breakdowns.
10. Switch the top-right role selector between Admin, Student, Faculty, and Reviewer. Use **Role Schedule** for personal timetables.

## XML Import

Use `sample-data/itc-mini.xml` on the Data page.

The importer rejects:

- Malformed XML
- Duplicate identifiers
- Unknown course or room references
- Empty time domains
- Non-positive capacities
- Files larger than 5 MB
- Classes that cannot fit any allowed room

Validation completes before the active dataset is replaced.

## Run Tests

Backend:

```bash
cd backend
../.venv/bin/pytest -q
```

Frontend:

```bash
cd frontend
npm test -- --run
npm run build
```

## API Overview

- `POST /api/datasets/sample/load`
- `POST /api/datasets/import`
- `POST /api/schedules/generate`
- `GET /api/schedules/{version_id}/timetable`
- `GET /api/schedules/{version_id}/conflicts`
- `POST /api/schedules/{version_id}/what-if`
- `POST /api/schedules/{version_id}/repairs`
- `POST /api/schedules/{version_id}/repairs/{repair_id}/apply`
- `GET /api/versions`
- `GET /api/versions/compare`
- `POST /api/versions/{version_id}/restore`
- `GET /api/students/{student_id}/schedule`
- `GET /api/faculty/{faculty_id}/schedule`
- `GET /api/review/{version_id}`

All failures use the following envelope:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Error description",
    "details": {}
  }
}
```

## Safety and Reproducibility

- Hard constraints are evaluated before soft penalties.
- An infeasible class is reported as unplaced instead of being forced into a collision.
- Invalid imports and what-if edits do not replace accepted state.
- Applied repairs and restores create immutable child versions with audit events.
- Identical data, configuration, and seed reproduce identical placements.

## Prototype Limits and CP2 Extensions

This is a demonstration baseline, not a production optimizer or a claim of research-level superiority.

Production work should add:

- Full ITC 2019 schema coverage
- OR-Tools CP-SAT and ALNS baselines
- PostgreSQL database integration
- Institutional authentication
- Independent benchmark partitions
- Richer section dependencies
- Calibrated confidence and abstention
- ERP and calendar integrations

The service boundaries under `backend/app/services` are deliberately separated so scheduling, sectioning, evaluation, repair, and persistence can be upgraded independently.
"# capstone" 
