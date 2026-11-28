# SchedLab — CPU Scheduling Simulator & ML Predictor

SchedLab is an educational single-core scheduling simulator. Enter a workload, compare four scheduling policies using execution timelines and performance metrics, and obtain a workload-based recommendation.

**Live demo:** https://schedlab-cpu-simulator.onrender.com/

## Features

- Editable process IDs, arrival times, burst times, priorities and Round Robin quantum.
- Balanced, high-variance and staggered workload presets.
- Colored Gantt timelines, per-process metrics and aggregate comparisons.
- Custom decision-tree recommendation and direct-score fallback.
- Persistent simulation history with workload reload.
- Compiled C++17 engine with a Python reference fallback.

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, vanilla JavaScript, Django templates |
| Backend | Python, Django 5.2–5.x, native JSON views |
| Computation | C++17, Python reference engine |
| ML | Custom Python CART decision tree, JSON serialization |
| Database | PostgreSQL via DATABASE_URL; SQLite when unset |
| Hosting | Render, Gunicorn, WhiteNoise; external PostgreSQL such as Neon |

No Django REST Framework, scikit-learn, Random Forest or joblib is required by this implementation.

## Architecture

```mermaid
flowchart TD
 A[Browser / Workload Studio] -->|JSON request| B[Django views]
 B --> C[C++ engine or Python fallback]
 C --> B
 B --> D[Decision tree and scoring]
 D --> B
 B --> E[(Database)]
 B -->|JSON results| A
```

Django validates the submission, executes the scheduling engine, calculates a recommendation, saves the simulation and returns JSON. The browser renders the results using JavaScript. The C++ executable exchanges JSON through standard input and output with a five-second timeout. If the executable is absent, the application uses its Python reference engine.

## Scheduling algorithms

| Policy | Type | Selection rule |
|---|---|---|
| FCFS | Non-preemptive | Earliest arrival, then ID |
| SJF | Non-preemptive | Shortest burst among ready processes, then arrival and ID |
| Round Robin | Preemptive | FIFO queue with a configurable quantum |
| Priority | Non-preemptive | Lowest numerical priority, then arrival and ID |

The C++ implementation scans vectors for FCFS, SJF and Priority, using `min_element`; these scheduling loops take O(n²) time. Round Robin sorts arrivals and uses a FIFO queue. Its scheduling loop takes O(n log n + K), where K is the number of execution slices; additional timeline processing includes linear ID lookup per segment. Adjacent segments belonging to the same process are merged. Idle intervals are marked `IDLE`.

## Metrics

- Turnaround time = completion time − arrival time.
- Waiting time = turnaround time − burst time.
- Response time = first execution time − arrival time.
- CPU utilization = busy time / elapsed simulation time × 100.
- Throughput = completed processes / elapsed simulation time.
- Context switches count changes between consecutive different executing processes, excluding transitions through idle intervals.

Times are abstract time units; context-switch duration is not simulated.

## Machine learning

The training script generates 2,400 reproducible synthetic workloads with 2–12 processes and varied arrival patterns, bursts, priorities and quantum values. Each is labeled by running all policies and minimizing:

`score = 0.5 × average_waiting / max_waiting + 0.5 × average_response / max_response`

A zero maximum is replaced by 1. Ties follow FCFS, SJF, RR, Priority order. The implemented classifier recursively splits features using Gini impurity, with maximum depth 7, stopping when fewer than 12 samples remain or impurity gain is below 0.002 (among other stopping conditions).

| Feature | Definition |
|---|---|
| process_count | Number of processes |
| burst_mean | Mean burst duration |
| burst_std | Population standard deviation of burst durations |
| burst_cv | Burst standard deviation / mean |
| arrival_density | Count / (latest arrival − earliest arrival + mean burst) |
| priority_mean | Mean priority |
| priority_spread | Maximum − minimum priority |
| quantum_burst_ratio | Quantum / mean burst |

### Committed evaluation results

| Metric | Value |
|---|---|
| Dataset | 2,400 |
| Training | 1,919 |
| Testing | 481 |
| Correct predictions | 390 |
| Accuracy | 81.08% |
| Target | 80% (met) |
| Labeling engine | Python reference fallback |

The committed dataset contains 330 FCFS, 1,403 SJF and 667 RR labels, and no Priority labels. Thus the saved evaluation does not establish predictive performance for Priority scheduling, although the simulator supports it. These are saved evaluation results, not a newly reproduced experiment.

At inference, the model prediction takes precedence over the direct-score winner when the model is available; it is not guaranteed to minimize the actual score. If model loading fails, the direct-score winner is returned.

## Repository structure

```text
engine/main.cpp                 C++ scheduler
simulator/engine.py             Subprocess integration
simulator/reference_engine.py   Python fallback
simulator/views.py              Request validation and API
simulator/models.py             SimulationRun model
simulator/recommend.py          Features and recommendation
simulator/classifier.py         JSON tree inference
simulator/tests.py              Automated workflow tests
scheduler_site/settings.py     Django configuration
scheduler_site/urls.py         URL routing
scripts/train_model.py          Dataset generation and training
static/app.js                   Browser interactions and rendering
static/app.css                  Styling
templates/index.html            Dashboard
data/model.json                 Trained tree
data/evaluation.json            Saved evaluation
data/synthetic_workloads.csv    Training data
build.sh                       Deployment build
render.yaml                    Render configuration
requirements.txt               Python dependencies
```

## Local setup

Use Python 3.12 (the deployment specifies 3.12.3) and optionally a C++17 compiler.

```bash
git clone https://github.com/sneha973/CPU-scheduling-simulator.git
cd CPU-scheduling-simulator
python -m venv .venv
```

Activate with `source .venv/bin/activate` on Linux/macOS or `.\.venv\Scripts\Activate.ps1` in PowerShell.

```bash
pip install -r requirements.txt
mkdir -p build
g++ -std=c++17 -O2 engine/main.cpp -o build/scheduler_engine
python manage.py migrate
python manage.py runserver
```

On Windows create the build directory and compile to `build/scheduler_engine.exe` instead. Compilation is optional if using the Python fallback. Visit http://127.0.0.1:8000/.

## API

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Dashboard |
| POST | `/api/simulate/` | Simulate and persist a workload |
| GET | `/api/history/` | Latest 25 runs |
| GET | `/health/` | Basic service health |

Example simulation request:

```json
{
  "quantum": 2,
  "processes": [
    {"id": "P1", "arrival": 0, "burst": 5, "priority": 2},
    {"id": "P2", "arrival": 1, "burst": 3, "priority": 1}
  ]
}
```

The response contains the run ID, creation timestamp, workload, quantum, results for each algorithm, and recommendation (including features and scores). Each algorithm includes timeline, process_metrics and aggregate data. Requests from the browser include a CSRF token. Invalid input returns HTTP 400; engine runtime errors such as a timeout return HTTP 503.

Validation permits 1–100 processes, positive integer quantum, unique IDs of 1–24 permitted characters (letters, digits, underscore and hyphen), and integer arrival/priority values from 0 to 1,000,000 and burst values from 1 to 1,000,000. `IDLE` is reserved.

## Database

The application uses one Django ORM model, `SimulationRun`, with an automatic primary key, `created_at`, `workload` (JSONField), `quantum`, `results` (JSONField) and `recommendation` (JSONField). Process metrics and timelines are stored inside JSON rather than separate relational tables.

Set `DATABASE_URL` to a PostgreSQL connection string for PostgreSQL storage. Without it, Django uses local `db.sqlite3`. Do not commit database credentials.

## Deployment

The Render blueprint uses `./build.sh` for dependency installation, optional compilation and static collection. The start command runs migrations and launches Gunicorn. Configure `DATABASE_URL` with your PostgreSQL provider, a secure `SECRET_KEY`, and `DEBUG=false`. The blueprint generates a secret key and requests the database URL separately. Production database SSL is required by settings. The health endpoint checks the HTTP service, not database connectivity or the active computation engine.

## Testing and retraining

```bash
python manage.py test
python scripts/train_model.py
```

The committed test file contains seven test methods covering hand-checked metrics, algorithm order, invalid inputs, idle intervals, health, persistence and CSRF. Running the suite is required to establish current pass status.

Retraining regenerates the CSV, model and evaluation files. The current training script specifically checks `build/scheduler_engine.exe` even on Linux/macOS; without that path it uses Python labeling. The runtime engine selector is platform-aware.

## Limitations and future work

- Single-core, single CPU burst per process; no I/O scheduling or actual kernel integration.
- No simulated context-switch time or dynamic priority aging.
- Synthetic training distribution, imbalanced classes and no Priority training labels.
- Large workloads with small quantum can produce many slices; consider stronger work limits.
- Future improvements include multicore scheduling, real workload traces, objective redesign, broader model evaluation and consistent engine path selection during training.

## Contributors

- Palak Pachori — Core engine
- Sneha Mishra — Web backend and machine learning

ES-451 Minor Project, B.Tech Computer Science & Technology, ADGIPS.
