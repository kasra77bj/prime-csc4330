# 21 · Code documentation

What is built, what each file does, what the tests cover, and why the system is designed this way. Written from the code at commit `1ce2f4a`. The other files in `docs/` are the plans the code was built from; where they disagree with this file, this one describes the code.

1. [Architecture](#1-architecture)
2. [What is implemented](#2-what-is-implemented)
3. [What each file does](#3-what-each-file-does)
4. [Tests](#4-tests)
5. [Design choices and reasons](#5-design-choices-and-reasons)
6. [What is simulated, and known limits](#6-what-is-simulated-and-known-limits)

## 1. Architecture

![PRIME architecture](architecture.svg)

PRIME has three running parts: a React app in the browser, one FastAPI process, and a PostgreSQL database. There is no printer attached. The **replay runner** plays a recorded print one row at a time, and the rest of the system treats those rows as live sensor data.

What happens during a print:

1. An operator presses **Start print**. The REST API creates a replay runner for that print, which first waits 2 seconds for the sensor pre-check.
2. Each step, the runner takes one row (one second of print time), saves it to the database, then sends it to everyone watching that print.
3. The alert rules check every row. A warning notifies the operator. A critical alert also notifies the engineer and **pauses the print**.
4. Four times per layer, at a vision checkpoint, both models run: XGBoost predicts the pump speed and the Random Forest predicts the wait between layers.
5. If the models disagree with the current settings, the suggestion engine proposes a change, with reasons.
6. An engineer accepts, modifies or rejects it. The runner applies an approved change at the start of the next layer. If a critical alert had paused the print, accepting or modifying resumes it.
7. When the print ends, the quality score and report are generated and the team is notified.

## 2. What is implemented

| Story | What the user can do | Main code |
|---|---|---|
| US-01 | Sign in with a password and a 6-digit code; enroll an authenticator app | `api/v1/auth.py`, `LoginPages.tsx` |
| US-02 | Create users, assign roles, deactivate accounts | `api/v1/users.py`, `AdminPages.tsx` |
| US-03, US-04 | Watch temperature, pump, speed, nozzle and layer size live | `replay/runner.py`, `LiveMonitorPage.tsx` |
| US-05 | See measured layer width and height against the target; flag a bad measurement | `api/v1/data.py`, `VisionPage.tsx` |
| US-06 | Get warned in plain language; acknowledge or escalate | `alerts/engine.py`, `AlertsPage.tsx` |
| US-07 | Pause, resume, or hold to stop, from every print screen | `replay/manager.py`, `ControlBar.tsx` |
| US-08 | Graph any signal over a chosen window | `api/v1/data.py`, `TrendsPage.tsx` |
| US-09, US-10 | See an AI suggestion with reasons; accept, modify or reject it | `ml/`, `AiPage.tsx` |
| US-11 | Change a setting without the AI, with a required note | `api/v1/ai.py`, `AiPage.tsx` |
| US-12, US-13 | Read the print report; export CSV, JSON or PDF | `reports/service.py`, `ReportPages.tsx` |

Also built: first-login onboarding, badges and a team goal, an audit log, and an admin panel for running the demo.

**Roles.** Operators run prints. Engineers also decide on AI suggestions. Managers read reports. Admins manage users but cannot control prints. Team leads have the engineer and admin permissions combined.

## 3. What each file does

### Backend: `backend/app/`

| File | What it does |
|---|---|
| `main.py` | Builds the app. On startup it loads the models, resumes prints that were active before a restart, and starts the background print. |
| `config.py` | Reads settings from the environment or `.env`. |
| `db.py` | Opens database connections; gives each request its own session. |

**`core/`: rules every endpoint shares**

| File | What it does |
|---|---|
| `rbac.py` | The one table of which role may do what, and the check each endpoint uses. |
| `security.py` | Password hashing, 2FA codes, sign-in tokens. |
| `audit.py` | Records who did what. |
| `notify.py` | Saves a notification and sends it to the user's screen. |
| `errors.py` | Gives every error the same JSON shape. |

**`models/`: the 28 database tables**

| File | What it does |
|---|---|
| `base.py` | Shared base class and the fixed value lists (roles, statuses, signals). |
| `identity.py` | Users, sites, refresh tokens, audit log. |
| `equipment.py` | Printers, sensors, jobs, signal limits. |
| `data.py` | Datasets, print sessions, readings, layers, checkpoints, camera frames. |
| `ml.py` | Model versions, predictions, recommendations, adjustments. |
| `ops.py` | Alerts, escalations, control events, notifications, reports, badges, onboarding, shift goals. |

**`replay/`: the print engine**

| File | What it does |
|---|---|
| `runner.py` | Plays one print: reads rows, opens and closes layers, applies approved changes, saves, publishes, and auto-pauses on a critical alert. |
| `manager.py` | Owns all runners: start, pause, resume, stop, recovery after a restart, and the fast replay that fills in yesterday's print. |
| `scenario.py` | Loads a scenario file and calculates how later rows react to a changed pump or print speed. |
| `source_csv.py` | Imports a CSV or Excel recording: renames columns, recalculates model inputs, checks ranges, writes Parquet and a data report. |

**`ml/`, `alerts/`, `reports/`, `gamification/`, `ws/`**

| File | What it does |
|---|---|
| `ml/registry.py` | Loads both models once, runs predictions and SHAP explanations. |
| `ml/service.py` | Runs the models at each checkpoint and stores the predictions. |
| `ml/recommend.py` | Decides when to suggest a change, writes the reasons, and records the engineer's decision. |
| `alerts/engine.py` | The alert rules, plus the code that saves alerts and notifies people. |
| `reports/service.py` | Quality score, report numbers, summary text, CSV and JSON export. |
| `gamification/service.py` | Badge rules, clean-layer streak, shift summary, team goal. |
| `ws/hub.py` | Sends live events to browsers and keeps the last 2,000 per channel for reconnecting clients. |

**`api/v1/`: REST endpoints**

| File | Endpoints for |
|---|---|
| `auth.py` | Sign-in, 2FA, token refresh, sign-out |
| `users.py` | Users, sites, own profile, notifications, onboarding, achievements, audit log |
| `sessions.py` | Printers, sensors, jobs, print sessions, start/pause/resume/stop |
| `data.py` | Reading history, layers, vision measurements, dashboard numbers |
| `alerts.py` | Alert list, acknowledge, resolve, escalate |
| `ai.py` | Predictions, suggestions, decisions, manual changes, model details |
| `reports.py` | Report, quality score, exports |
| `demo.py` | Reset, speed, jump to layer, triggers, simulated network drop (demo mode only) |

`schemas/common.py` defines request and response formats. `seed/seed.py` creates the demo users, printers, jobs and prints. The `__init__.py` files mark Python packages; `models/__init__.py` also collects the tables in one import.

**Outside `app/`**

| File | What it does |
|---|---|
| `alembic/versions/*_initial_schema.py` | Creates the tables. |
| `alembic/versions/*_lead_role_auto_pause.py` | Adds the team-lead role and allows pauses with no user behind them. |
| `alembic/env.py`, `script.py.mako`, `alembic.ini` | Migration tool setup. |
| `pyproject.toml`, `Dockerfile` | Python packages with pinned versions; the container image. |

### Frontend: `frontend/src/`

| File | What it does |
|---|---|
| `main.tsx`, `App.tsx` | Start the app; list all routes; restore the session after a reload. |
| `api/client.ts` | Sends requests, refreshes an expired sign-in once, downloads files. |
| `api/schema.d.ts` | Types generated from the backend. Do not edit by hand. |
| `api/types.ts` | Short names for those types, plus types for endpoints that return free-form JSON. |
| `ws/socket.ts` | The single WebSocket: reconnects and asks for missed events. |
| `store/auth.ts`, `store/live.ts` | The signed-in user and permissions; live values per print. |
| `hooks/useSessionStream.ts` | Loads a print over REST, then keeps it current from live events. |
| `hooks/useNotifications.ts` | Fills the bell menu and shows pop-up messages. |
| `lib/format.ts`, `lib/prefs.ts` | Number, time and unit formatting; muted-reminder preferences. |
| `layouts/AppShell.tsx` | Sidebar, top bar, and the critical-alert banner. |
| `layouts/PrintLayout.tsx` | Tabs, alert and auto-pause banners, and the control bar on every print screen. |
| `styles/tokens.css`, `index.css` | The team's colors; global and print styles. |

**`pages/`**

| File | Screens |
|---|---|
| `LoginPages.tsx` | Sign-in, 2FA code, authenticator setup |
| `OnboardingPages.tsx` | Welcome, role, guided tour, connect a printer |
| `DashboardPage.tsx` | Key numbers, printers, items needing attention |
| `LiveMonitorPage.tsx` | Live tiles, suggestions, quality ring |
| `VisionPage.tsx` | Drawn layer view with measurements |
| `TrendsPage.tsx` | Signal charts and CSV download |
| `AiPage.tsx` | Suggestion review, manual change panel, change log |
| `AlertsPage.tsx` | All alerts with filters |
| `ReportPages.tsx` | Session list and print report |
| `AdminPages.tsx` | Users and audit log |
| `MorePages.tsx` | Achievements, demo panel, settings |
| `FoundationPage.tsx`, `FoundationPage.test.tsx` | Unused since Phase 2; safe to delete |

**`components/`**

| File | What it does |
|---|---|
| `AiRecommendationCard.tsx` | One suggestion with its Accept, Modify and Reject controls |
| `EffectChart.tsx` | Small chart of the expected effect |
| `AlertBanner.tsx` | The most severe open alert |
| `ControlBar.tsx`, `HoldToStopButton.tsx` | Print controls; stop needs a 1.5-second hold |
| `MetricTile.tsx`, `Sparkline.tsx`, `StatusPill.tsx` | Live value tile, its small line chart, its status label |
| `LockedButton.tsx` | Shows an action the role can't use, and why |
| `ConnectionPill.tsx`, `Toaster.tsx` | Connection status; pop-up messages |
| `Button.tsx`, `Logo.tsx` | Shared button and logo |

Tool settings: `vite.config.ts`, `tailwind.config.ts`, `tsconfig*.json`, `eslint.config.js`, `postcss.config.js`, `index.html`, `package.json`, `package-lock.json`, `Dockerfile`, `test-setup.ts`, `vite-env.d.ts`.

### Data, models and project files

| Path | What it does |
|---|---|
| `data/generator/generate_datasets.py` | Creates the demo recordings. |
| `data/generated/`, `data/reports/` | Those recordings, and a value summary of each. |
| `data/mappings/*.yaml` | Match each file's columns to PRIME's names. |
| `data/scenarios/demo.yaml`, `background.yaml` | Speed, no-action branch and triggers for the demo print and the background print. |
| `ml/model_config.yaml` | Model input order and suggestion limits. |
| `ml/inspect_models.py`, `ml/MODEL_REPORT.md` | Checks the model files; the resulting report. |
| `ml_models/` | The trained models. The 125 MB Random Forest is too large for GitHub and must be copied in. |
| `raw_data/` | The team's lab measurements. |
| `docker-compose.yml`, `Makefile`, `.env.example` | Run everything; shortcuts; sample settings. |

## 4. Tests

Run on 3 December 2026 at commit `1ce2f4a`: **115 of 115 backend tests and 6 of 6 frontend tests passed.** The end-to-end script was not rerun on this commit; its last recorded run (24 November, 25 of 25 steps) was before auto-pause was added.

### Backend: `backend/tests/` (115 tests)

They run against a separate database, `prime_test`, which is deleted and rebuilt on every run.

| File | What it proves |
|---|---|
| `test_rbac.py` (77) | All 15 permissions for all 5 roles; real endpoints refuse the wrong role; a team lead can manage users and read raw data. |
| `test_phase3.py` (7) | Quality formula, report contents and access, exports, report after a stopped print, badges and audit log, escalation receipt, and that the demo reset finishes. |
| `test_ml_loop.py` (6) | Accept, modify and reject all work; a critical alert pauses the print until the engineer decides; a late fix returns the print to the corrected track. |
| `test_auth.py` (5) | 2FA is required, each sign-in step works only once, accounts lock after 5 wrong passwords, remembered devices skip 2FA, new users must enroll. |
| `test_replay.py` (5) | Two runs give identical results; changes apply at the next layer; pausing takes under 0.3 s; a restart resumes where it stopped. |
| `test_ws_and_api.py` (5) | Reconnecting clients get what they missed; escalations reach the assigned engineer; history endpoints; invalid tokens are refused. |
| `test_alert_rules.py` (4) | Warnings need 3 readings, criticals need 2, recovery needs 10; lost sensors; rapid temperature changes. |
| `test_models_and_data.py` (3) | Model input order; the demo data still gives the recorded predictions and the intended story. |
| `test_schema_and_seed.py` (3) | Seeding twice is safe; the database refuses a manual change without a note and a second active print on one printer. |

`conftest.py` holds the shared setup.

### Frontend: `components.test.tsx` (6 tests)

Operators see a locked Accept button; status always has text as well as color; stop fires only after a full hold; the banner picks the worst alert; layer-size grading; chart statistics.

### End to end: `frontend/e2e/`

`demo.mjs` (25 steps) plays the demo script in real browser windows as four different users, then a print where nobody reacts. `edits_check.mjs` takes screenshots of the 25 November changes for a person to review (set `CHROME_PATH` first). **Both reset the demo data first.**

### Running them

```powershell
docker compose up -d db                                  # Postgres for the backend tests
cd backend; .venv\Scripts\python -m pytest -q            # on Windows, "make test" looks in the wrong venv folder
cd ..\frontend; npm test
npm run e2e                                              # needs the backend and frontend running
```

## 5. Design choices and reasons

**Replay a recording instead of connecting a printer.** The demo has to work offline and show the same events every time. The rest of the code only sees incoming readings, so a real data source could replace the runner's input later.

**One backend process, with no message queue.** The system runs on one laptop, so a queue would add parts that can fail without adding anything. The cost: it cannot be spread over several servers as it is.

**Save first, then show.** Readings are stored before they are sent, and every event is numbered. After a dropped connection, the browser asks for everything since its last number, or reloads from the database if the gap is too long.

**The AI advises; a person decides.** A wrong change can ruin a print. Suggestions come with reasons and are never applied on their own, and the size of an AI change is capped. Approved changes start at the next layer, so a layer is never printed with two settings.

**Critical alerts pause the print.** In this replay an engineer may have under 10 seconds to react to a problem. Pausing gives the team time to review it.

**Alerts wait for several readings.** One odd reading should not raise an alarm, and a value hovering at its limit should not turn the alert on and off.

**Models run at checkpoints, using exact measurements.** Both models are tree-based: a tiny change in input can move the output a lot. Using the checkpoint's own row instead of an average keeps predictions stable and repeatable.

**The replay engine doesn't know about the models.** The ML code attaches itself to the runner, so replay can be tested without it.

**The database enforces safety rules.** One active print per printer, one open suggestion per setting, and a required note on manual changes are database constraints. A bug in the app cannot bypass them.

**One permission table, and locked buttons instead of hidden ones.** Every endpoint uses the same table, so roles cannot drift apart. A visible locked button tells people the action exists and who to ask.

**Short sign-in tokens plus a protected refresh cookie.** The access token lasts 15 minutes and stays in memory. The refresh cookie can't be read by page scripts and is replaced at every use.

**Motor power is stored signed but shown positive.** The models were trained on the lab's negative values, which would confuse an operator.

**Two kinds of state in the frontend.** TanStack Query handles data fetched on request; Zustand handles values that change every second. One WebSocket serves every screen.

**Report text comes from a template, not a language model.** It works offline and cannot invent numbers.

**Rewards are for attention and quality, never speed.** Goals belong to the team and there is no ranking of people, so nobody gains by ignoring an alarm.

## 6. What is simulated, and known limits

**Model accuracy is not proven by this demo.** The demo recordings are synthetic and were generated so the models' output fits the demo story. The report's "model agreement" therefore says little about accuracy. On the 20 real lab rows, XGBoost was off by 9.7 RPM on average and the Random Forest matched none of them: every row used a 5-minute delay at about 16 °C, where it predicts 1 minute (`ml/MODEL_REPORT.md`, section 4).

**Simulated parts**
- There is no camera. The Vision picture is drawn from the recorded measurements, and its 93 % confidence is a fixed value.
- Camera calibration during onboarding is an animation, and the sensor test reads recorded rows.
- XGBoost's confidence is a formula based on how steady its predictions are, not a probability.
- The "predicted effect" chart, and how the layer reacts to a changed setting, are formulas and not model output.

**Security limits to fix before real use**
- The 2FA step has no limit on wrong codes while a sign-in is open (5 minutes).
- Site access only filters the printer list. Sessions, alerts and live channels are visible to every signed-in user.
- The WebSocket address contains the access token, so it shows up in server logs.
- Demo mode accepts a fixed 2FA code for the demo accounts, and the default secret key is in the repository. Turn demo mode off and set `JWT_SECRET`.

**Unused code**
- Alerts for *predicted* problems are defined but never raised.
- The `load_models_on_startup` setting and the `branch_dataset_id` column are never read.
