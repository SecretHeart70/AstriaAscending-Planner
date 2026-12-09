# AstriaAscending‑Planner

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0d9488?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-dc2626?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-65a30d?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a> <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-ea580c?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a>
</div>

## Overview

AstriaAscending‑Planner is a modular, extensible planning engine designed for the creation, manipulation, and execution of complex, hierarchical task structures. It is built with a focus on clarity, maintainability, and ease‑of‑integration, making it suitable for a wide range of domains such as project management, game AI, scientific workflow orchestration, and personal productivity tools.

The repository provides a clean, well‑documented codebase written in **Python 3.11+** and **TypeScript** (for the optional web UI). All components follow the **PEP 8** and **Airbnb** style guides, and the project is fully type‑checked with **mypy** and **eslint**.

AstriaAscending‑Planner is intentionally agnostic: the core planner does not enforce any particular data storage, UI framework, or deployment model. Instead, it exposes a set of clearly defined interfaces that allow developers to plug in custom persistence layers, visualization components, or domain‑specific logic without modifying the core engine.

Whether you are building a small personal to‑do list or a large‑scale distributed workflow system, AstriaAscending‑Planner offers the building blocks you need to model tasks, dependencies, resources, and constraints in a consistent, testable way.

---

## Key Features

- **Hierarchical Task Modeling**
 - Create tasks with unlimited depth of sub‑tasks.
 - Each node can store arbitrary metadata (e.g., priority, estimated duration, assigned resources).

- **Dependency Graph & Constraint Engine**
 - Express **finish‑to‑start**, **start‑to‑start**, **finish‑to‑finish**, and **custom** constraints.
 - Automatic cycle detection with detailed diagnostics.

- **Pluggable Persistence**
 - Built‑in adapters for **SQLite**, **PostgreSQL**, **MongoDB**, and an in‑memory store for rapid prototyping.
 - Interface (`IPlannerStorage`) enables you to implement any storage backend (e.g., cloud object stores, Redis).

- **Extensible Scheduler**
 - Default **critical‑path** scheduler computes optimal execution order based on durations and constraints.
 - Scheduler can be swapped for heuristic, AI‑driven, or domain‑specific algorithms via the `IScheduler` contract.

- **Rich Query API**
 - Fluent query builder to filter tasks by status, tags, date ranges, or custom predicates.
 - Supports pagination and streaming for large data sets.

- **Event‑Driven Architecture**
 - Publish‑subscribe system (`PlannerEventBus`) emits events such as `TaskCreated`, `TaskUpdated`, `ScheduleComputed`.
 - Enables real‑time UI updates, logging, or integration with external monitoring tools.

- **Comprehensive Testing Suite**
 - 200+ unit tests covering core logic, storage adapters, and scheduler behavior.
 - Continuous integration configured with **GitHub Actions** for linting, type checking, and test coverage.

- **Optional Web UI**
 - A lightweight **React** + **Vite** front‑end that visualizes task trees, Gantt charts, and dependency graphs.
 - Communicates with the backend via a clean **REST** API (OpenAPI‑generated client).

- **Internationalization Ready**
 - All user‑facing strings are externalized using **i18next**, allowing effortless translation.

- **Documentation & Examples**
 - Auto‑generated API reference with **MkDocs**.
 - Example projects for **CLI**, **Flask**, and **FastAPI** integrations.

---

## Configuration

AstriaAscending‑Planner can be configured through a single **YAML** file (`config.yaml`) or via environment variables. The configuration schema is validated at startup using **pydantic**.

```yaml
# config.yaml
planner:
 storage:
    provider: postgresql          # sqlite | postgresql | mongodb | memory
    connection:
      host: localhost
      port: 5432
      database: astria_planner
      user: planner_user
      password: ${DB_PASSWORD}    # can be injected from env
 scheduler:
    type: critical_path
    max_concurrent_tasks: 10
 logging:
    level: INFO
    handlers:
      - console
      - file
 event_bus:
    enabled: true
    backend: redis                # redis | rabbitmq | in_memory
    connection:
      url: redis://localhost:6379
```

### Environment Variable Overrides

| Variable | Description | Example |
|----------|-------------|---------|
| `PLANNER_STORAGE_PROVIDER` | Overrides the storage provider defined in `config.yaml`. | `sqlite` |
| `PLANNER_LOG_LEVEL` | Sets the global log level (`DEBUG`, `INFO`, `WARN`, `ERROR`). | `DEBUG` |
| `PLANNER_SCHEDULER_MAX_CONCURRENCY` | Maximum number of tasks that may run in parallel. | `20` |
| `EVENT_BUS_ENABLED` | Enable or disable the event bus (`true`/`false`). | `false` |

The application loads configuration in the following order (highest priority first):

1. **Explicit arguments** passed to the `Planner` constructor.
2. **Environment variables** prefixed with `PLANNER_` or `EVENT_BUS_`.
3. **`config.yaml`** located at the project root or a path supplied via `--config`.
4. **Default values** defined in `defaults.py`.

---

## Usage Steps

Below is a step‑by‑step guide that demonstrates how to get a basic planner up and running, create a task hierarchy, and compute a schedule. The same workflow applies whether you are using the pure Python library or the optional web UI.

### 1. Install the Package

```bash
# Using pip (recommended)
pip install astriaascending-planner

# Or install from source for development
git clone https://github.com/yourorg/AstriaAscending-Planner.git
cd AstriaAscending-Planner
pip install -e .[dev] # includes testing, linting, and UI dependencies
```

### 2. Initialise the Planner

```python
from astriaascending_planner import Planner, ConfigLoader

# Load configuration (automatically reads config.yaml and env vars)
config = ConfigLoader().load()
planner = Planner(config)
```

### 3. Create Tasks

```python
# Root task (project)
project = planner.create_task(
    title="Launch New Product",
    description="All activities required to bring the product to market.",
    metadata={"priority": "high", "owner": "product_manager"}
)

# Sub‑tasks
design = planner.create_task(
    title="Design Phase",
    parent_id=project.id,
    metadata={"estimated_hours": 120}
)

development = planner.create_task(
    title="Development Phase",
    parent_id=project.id,
    metadata={"estimated_hours": 300}
)

testing = planner.create_task(
    title="Testing Phase",
    parent_id=project.id,
    metadata={"estimated_hours": 80}
)
```

### 4. Define Dependencies

```python
# Development cannot start until design is finished
planner.add_dependency(
    predecessor_id=design.id,
    successor_id=development.id,
    type="finish_to_start"
)

# Testing starts after development finishes
planner.add_dependency(
    predecessor_id=development.id,
    successor_id=testing.id,
    type="finish_to_start"
)
```

### 5. Compute a Schedule

```python
schedule = planner.compute_schedule()
for entry in schedule.entries:
    print(f"Task {entry.task.title} -> start: {entry.start}, end: {entry.end}")
```

### 6. Persist Changes

All modifications are automatically persisted through the configured storage backend. However, you can force a manual flush if you are using a transactional store:

```python
planner.flush() # commits pending changes
```

### 7. Run the Optional Web UI

```bash
# From the repository root
cd ui
npm install
npm run dev # starts Vite dev server at http://localhost:5173
```

The UI connects to the backend using the REST endpoint `http://localhost:8000/api/v1`. You can explore the task tree, edit metadata, and watch the schedule recompute in real time.

### 8. Deploy to Production

For production deployments, a typical Docker Compose file looks like this:

```yaml
version: "3.9"
services:
 planner-api:
    image: yourregistry/astriaascending-planner:latest
    env_file: .env
    ports:
      - "8000:8000"
    volumes:
      - ./config.yaml:/app/config.yaml:ro
    depends_on:
      - db
      - redis

 db:
    image: postgres:15
    environment:
      POSTGRES_USER: planner_user
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: astria_planner
    volumes:
      - pgdata:/var/lib/postgresql/data

 redis:
    image: redis:7
    ports:
      - "6379:6379"

volumes:
 pgdata:
```

Deploy with `docker compose up -d`. The API will be reachable at `http://localhost:8000`, and the UI (if built into the same image) can be served from the same host.

---
