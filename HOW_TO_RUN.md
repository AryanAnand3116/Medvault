# MedVault — How to Run

All data is synthetic. This is a research prototype, not a clinical tool.

## What you need

- Python 3.12 (3.10+ should work)
- Node.js 20 or newer (includes npm)
- About 500 MB of free disk space

Run every command from a terminal. Paths below are relative to the `medvault` folder.

## First-time setup

Do these once after unzipping. The zip does not contain the trained models, the database or the frontend packages, so they are created here.

### 1. Install backend packages

```bash
cd backend
pip install -r requirements.txt
```

### 2. Build the features and train the models (about 4 minutes)

```bash
cd ../ml
python features.py
python train.py
python explain.py
```

This creates `ml/data/features.parquet`, seven `.pkl` model files in `ml/models/`, and the SHAP importances. Results are reproducible (seed 42).

### 3. Create the database (about 20 seconds)

```bash
cd ../backend
python seed.py
```

### 4. Install frontend packages

```bash
cd ../frontend
npm install
```

## Start the app

You need two terminals, both left open.

**Terminal 1 — backend** (from `medvault/backend`):

```bash
python -m uvicorn app.main:app --port 8000
```

**Terminal 2 — frontend** (from `medvault/frontend`):

```bash
npm run dev
```

Then open **http://localhost:5173** in a browser.

A warning about `JWT_SECRET` being at its default is expected on a local machine.

## Sign in

Each account opens a different service.

| Username | Password | Service |
|---|---|---|
| `clinician` | `clin123` | Patient monitoring |
| `researcher` | `res123` | AI / ML analytics |
| `admin` | `admin123` | System management |

On the login page you can click a role card to fill the form.

## Suggested demo flow

1. Sign in as **clinician**. The dashboard shows high-risk and critical patients.
2. Open **Scenario Simulation** and pick a patient whose risk is LOW.
3. Choose **Deteriorating** and click **Advance 6 hours** three to five times.
4. Watch the risk score, its contributors, the alerts and the clinical timeline change. Exact numbers differ on every run.
5. Switch the scenario to **Improving** and advance again to see the risk fall.
6. Sign out, sign in as **researcher**: Model Lab, Model Performance, Trajectory Analysis.
7. Sign out, sign in as **admin**: Users, Roles & Permissions, Audit Logs (your earlier actions are listed), System Health.
8. To show access control, stay signed in as researcher and open `http://localhost:5173/admin/users` — the page is refused, and the API returns 403.

## Reset the demo data

Simulation adds hours to patients. To go back to the original data:

1. Stop the backend (Ctrl+C in Terminal 1). On Windows this is required, because the running server keeps the database file open.
2. From `medvault/backend`:

```bash
python seed.py
```

3. Start the backend again.

## Run the tests

From `medvault/backend` (the database must already be seeded):

```bash
python -m pytest tests -q
```

Expected: `174 passed`. The tests work on a temporary copy of the database, so your demo data is not changed.

## Troubleshooting

| Problem | Fix |
|---|---|
| `FileNotFoundError` for a `.pkl` or `features.parquet` | Step 2 of the setup was skipped or did not finish. |
| `no such table` or an empty patient list | Run `python seed.py` from `backend`. |
| `PermissionError ... sepsis_ai.db` when seeding | Stop the backend first, then seed. |
| Login page says the API is not reachable | The backend is not running on port 8000. |
| Port 5173 or 8000 already in use | Close the other program, or run the backend with `--port 8001` and change the proxy target in `frontend/vite.config.ts`. |
| `python` is not recognised | Try `py` instead of `python` on Windows. |
| First SHAP explanation is slow | Normal: the first one takes about 5 seconds, later ones about 1. |

## Useful links while running

- App: http://localhost:5173
- API documentation: http://localhost:8000/docs
- More detail: `README.md` and `docs/review3.md`
