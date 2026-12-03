<div align="center">

# NetPulse

**Network device monitoring, with resilient workflows built in.**

Register devices, track their status, and explore how distributed workflows recover from failure.

`FastAPI` &nbsp; / &nbsp; `React` &nbsp; / &nbsp; `MySQL` &nbsp; / &nbsp; `Saga Patterns`

[Get started](#get-started) &nbsp; &bull; &nbsp; [Architecture](#architecture) &nbsp; &bull; &nbsp; [API](#api) &nbsp; &bull; &nbsp; [Documentation](#documentation)

</div>

---

## The Project

NetPulse is a network-monitoring application with a FastAPI backend and a React dashboard. It keeps an inventory of routers, switches, and servers, and records an alert when a device transitions from online to offline. The project also demonstrates saga-based onboarding and event-driven alert escalation.

| Device monitoring | Resilient workflows | Flexible storage |
| --- | --- | --- |
| Register devices, update their status, and review alerts. | Explore orchestration, compensation, retries, and dead-letter recovery. | Run the API in memory or persist data to MySQL with Alembic migrations. |

### Saga execution report

The included report captures onboarding, rollback, idempotency, choreography, and recovery scenarios.

![NetPulse saga execution report showing onboarding and rollback scenarios](Saga/screenshots/00_saga_report_summary.png)

[Explore the saga guide](Saga/Saga.md) &nbsp; &rarr;

## Get Started

Run the API and dashboard locally without a database. You need Python 3.10+ and Node.js 20.19+ (20.x) or 22.12+.

### 1. Start the API

```bash
git clone https://github.com/Aaprakas/Capstone.git
cd Capstone
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
NETPULSE_STORAGE=memory uvicorn app.main:app --reload
```

The API is available at [localhost:8000](http://localhost:8000), with interactive documentation at [localhost:8000/docs](http://localhost:8000/docs). In-memory data is cleared when the API restarts.

### 2. Start the dashboard

In a second terminal:

```bash
cd Capstone/frontend
npm ci
npm run dev
```

Open [localhost:5173](http://localhost:5173). The frontend defaults to the API at `http://localhost:8000`; see [frontend/.env.example](frontend/.env.example) to configure another API URL.

### 3. Run the tests

From the repository root, with the Python environment activated:

```bash
python -m pytest -q tests
```

MySQL integration tests are skipped when the configured database is unavailable. The [runbook](docs/RUNBOOK.md) covers MySQL configuration and migrations.

## Architecture

```mermaid
flowchart LR
    UI[React dashboard] --> API[FastAPI routes]
    API --> Service[Device service]
    Service --> Repo[Repository]
    Repo --> Memory[In-memory storage]
    Repo --> MySQL[(MySQL)]
    Saga[Saga workflows] --> MySQL
```

The service layer keeps device rules separate from storage. Saga workflows add coordinated onboarding, compensating actions, idempotency, an outbox, and recovery for failed compensations. See the [project guide](docs/PROJECT_GUIDE.md) and [saga guide](Saga/Saga.md) for the details.

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/devices` | Register a device |
| `GET` | `/devices` | List devices |
| `GET` | `/devices/{device_id}` | Get a device |
| `PATCH` | `/devices/{device_id}/status` | Update status and create an alert on an online-to-offline transition |
| `GET` | `/alerts` | List alerts |
| `GET` | `/health` | Check API health |

## Repository Guide

| Path | What's inside |
| --- | --- |
| [`app/`](app/) | FastAPI routes, services, repositories, database models, and saga workflows |
| [`frontend/`](frontend/) | React and TypeScript dashboard |
| [`tests/`](tests/) | Backend and saga tests |
| [`alembic/`](alembic/) | Database migrations |
| [`Saga/`](Saga/) | Saga lab guide, execution report, and screenshots |
| [`CapstoneMongoDB/`](CapstoneMongoDB/) | Separate MongoDB implementation |
| [`FastApi/`](FastApi/) | Standalone FastAPI and SQLAlchemy lab |
| [`docs/`](docs/) | Project guide, runbook, and execution screenshots |

## Documentation

- [Project guide](docs/PROJECT_GUIDE.md) - architecture, endpoints, and an illustrated walkthrough.
- [Runbook](docs/RUNBOOK.md) - MySQL setup, migrations, verification, and troubleshooting.
- [Saga guide](Saga/Saga.md) - workflow design, scenarios, and execution instructions.
- [MongoDB implementation](CapstoneMongoDB/README.md) - setup and tests for the separate MongoDB project.
- [FastAPI and SQLAlchemy lab](FastApi/README.md) - the standalone async API lab.
- [Changelog](CHANGELOG.md) - release notes and project history.