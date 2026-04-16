# SPC777 Take-Home Test: Secure Multi-Service Application with Docker

**Module:** SPC777 - Cloud Computing for AI
**Assessment Type:** Take-Home Technical Test

---

## Scenario

You have been hired by **TaskMaster**, a company building a task management tool. Your job is to containerise their application following production-ready practices: security hardening, data persistence, resource control, and proper logging.

The application consists of a Python Flask API that manages tasks (create, list, complete) and a PostgreSQL database for storage. You will also add a simple admin dashboard.

---

## Starting Code

You are provided with the following skeleton in the `starter/` directory:

```
starter/
├── api/
│   ├── app.py              # Flask API with placeholder endpoints
│   └── requirements.txt    # flask, psycopg2-binary
├── dashboard/
│   └── index.html          # A simple admin dashboard page (complete)
└── init.sql                # Database schema
```

### `api/app.py` (skeleton)

```python
from flask import Flask, request, jsonify
import psycopg2
import os
import sys
from datetime import datetime

app = Flask(__name__)

# Helper: log every request to stdout
@app.after_request
def log_request(response):
    print(f"[{datetime.now().isoformat()}] {request.method} {request.path} -> {response.status_code}",
          flush=True)
    return response

def get_db():
    return psycopg2.connect(
        host=os.environ["DB_HOST"],
        port=os.environ.get("DB_PORT", "5432"),
        dbname=os.environ.get("DB_NAME", "taskmaster"),
        user=os.environ.get("DB_USER", "postgres"),
        password=os.environ["DB_PASSWORD"]
    )

@app.route('/tasks', methods=['GET'])
def list_tasks():
    # TODO: Return all tasks as JSON
    pass

@app.route('/tasks', methods=['POST'])
def create_task():
    # TODO: Accept JSON with "title" and optional "description"
    # TODO: Insert into the database with status 'pending'
    pass

@app.route('/tasks/<int:task_id>/complete', methods=['POST'])
def complete_task(task_id):
    # TODO: Update the task status to 'completed'
    pass

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### `init.sql`

```sql
CREATE TABLE IF NOT EXISTS tasks (
    task_id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    status VARCHAR(20) DEFAULT 'pending',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP
);
```

---

## Requirements

### Part A: Dockerfiles with Security Best Practices (25 marks)

1. **API Dockerfile** (`api/Dockerfile`):
   - Use `python:3.9-slim` as the base image.
   - Install dependencies from `requirements.txt` in a separate layer before copying source code.
   - Create a **non-root user** called `appuser` and switch to it with `USER` before `CMD`.
   - Set a **HEALTHCHECK** that curls the root endpoint every 30 seconds (you will need to install `curl`).
   - Expose port 5000.
   - Add a comment explaining why running as a non-root user is a security best practice.

2. **Dashboard Dockerfile** (`dashboard/Dockerfile`):
   - Use `nginx:alpine` as the base image.
   - Copy `index.html` into `/usr/share/nginx/html/`.
   - Expose port 80.

### Part B: Docker Compose (30 marks)

3. Write a `docker-compose.yml` that defines three services:

   | Service | Build | Host Ports | Depends On | Environment | Volumes |
   |---------|-------|------------|------------|-------------|---------|
   | `api` | `./api` | `5000:5000` | `db` | `DB_HOST=db`, `DB_NAME=taskmaster`, `DB_USER=postgres`, `DB_PASSWORD=secret` | None |
   | `dashboard` | `./dashboard` | `80:80` | None | None | None |
   | `db` | Image `postgres:13` | None | None | `POSTGRES_DB=taskmaster`, `POSTGRES_PASSWORD=secret` | Named volume `db-data` to `/var/lib/postgresql/data` |

4. Mount `init.sql` into `/docker-entrypoint-initdb.d/` so the schema loads automatically on first start.

5. Add **resource limits** to the API service: maximum 256MB memory, 0.5 CPUs. Add a comment explaining why resource limits are important in production.

6. Add **read-only volume mount** for the init script (append `:ro` to the mount). Add a comment explaining when read-only mounts should be used.

### Part C: Complete the Application (20 marks)

7. Complete the three `TODO` endpoints in `app.py`:
   - `GET /tasks` returns all tasks ordered by `created_at` descending.
   - `POST /tasks` accepts JSON with `title` (required) and `description` (optional), inserts a new task with status `'pending'`, and returns it.
   - `POST /tasks/<task_id>/complete` sets the task's `status` to `'completed'` and `completed_at` to the current timestamp.

### Part D: Logging and Operations (15 marks)

8. The skeleton code already logs every request to **stdout**. Verify this works by running the stack and checking logs:

   ```bash
   docker compose logs api
   ```

   In your `README.md`, explain:
   - Why writing logs to stdout/stderr is the recommended approach for containerised applications.
   - What would happen to logs written to a file inside the container if the container is removed.
   - How you could collect these stdout logs centrally in a production environment (mention Fluentd or another log collector).

9. Use `docker compose ps` and `docker stats` to verify your containers are running and show their resource usage. Include a screenshot or copy of the output in your README.

### Part E: Version Control and Documentation (10 marks)

10. Write a `README.md` that includes:
    - Instructions to build and run the stack.
    - Example `curl` commands to create a task, list tasks, and complete a task.
    - A brief explanation of the security features used (non-root user, resource limits, read-only mounts).

11. Include `.dockerignore` and `.gitignore` files.

12. Make **at least 5 meaningful commits** with clear messages.

---

## Deliverables

```
.
├── api/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── dashboard/
│   ├── index.html
│   └── Dockerfile
├── init.sql
├── docker-compose.yml
├── .dockerignore
├── .gitignore
├── README.md
└── .git/
```

---

## Marking Scheme

| Component | Marks |
|-----------|-------|
| Part A: Dockerfiles (non-root user, healthcheck, security comments) | 25 |
| Part B: Docker Compose (services, volumes, resource limits, read-only mount) | 30 |
| Part C: API endpoint completeness and correctness | 20 |
| Part D: Logging explanation and container verification | 15 |
| Part E: Version control and documentation | 10 |
| **Total** | **100** |

---

## References and Hints

### Course Material
- **Session 2** (Creating Custom Images): Dockerfile instructions, non-root user (`USER`), layer caching, `.dockerignore`.
- **Session 3** (Managing Containers): Named volumes, bind mounts, read-only mounts (`:ro`), `docker logs`, `docker stats`.
- **Session 4** (Docker Compose): Multi-service YAML, `depends_on`, environment variables, named volumes.
- **Session 5** (Advanced Docker): Non-root security, resource limits, centralized logging with Fluentd, logging drivers.

### Official Documentation
- **Dockerfile HEALTHCHECK**: https://docs.docker.com/engine/reference/builder/#healthcheck
- **Docker Compose deploy.resources**: https://docs.docker.com/compose/compose-file/deploy/
- **Non-root user in Dockerfile**: https://docs.docker.com/develop/develop-images/instructions/#user
- **PostgreSQL Docker image**: https://hub.docker.com/_/postgres -- explains `/docker-entrypoint-initdb.d/` for init scripts.
- **Docker logging drivers**: https://docs.docker.com/config/containers/logging/configure/
- **Fluentd log driver**: https://docs.docker.com/config/containers/logging/fluentd/

### O'Reilly (via QMUL Library)
- *Docker Deep Dive* by Nigel Poulton -- Chapters 7 (Dockerfiles) and 13 (Docker and Security).
- *Learn Docker in a Month of Lunches* by Elton Stoneman -- Chapter 6 (Multi-container apps) and Chapter 12 (Health checks).

### Hints

**Part A -- HEALTHCHECK syntax**:
```dockerfile
# Install curl first (slim images don't include it)
RUN apt-get update && apt-get install -y curl && rm -rf /var/lib/apt/lists/*

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD curl -f http://localhost:5000/ || exit 1
```
The healthcheck runs `curl` against your Flask app every 30 seconds. If it fails 3 times in a row, the container is marked unhealthy.

**Part A -- Non-root user**: The `python:3.9-slim` image is Debian-based, so use `adduser` (not `addgroup -S` which is Alpine-specific):
```dockerfile
RUN useradd -m appuser
USER appuser
```

**Part B -- Resource limits in Compose**:
```yaml
services:
  api:
    # ... other config ...
    deploy:
      resources:
        limits:
          memory: 256M
          cpus: "0.5"
```

**Part B -- Read-only mount**: When mounting `init.sql`, append `:ro` to make it read-only:
```yaml
volumes:
  - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
```
This prevents the container from accidentally modifying the file. Use read-only mounts for config files, SQL scripts, and any file the container should only read.

**Part D -- Why stdout logging matters**: Containers are ephemeral -- when a container is removed, everything inside its filesystem is deleted. If your app writes logs to `/var/log/app.log` inside the container, those logs vanish when the container is removed. Writing to stdout/stderr lets Docker capture the logs via its logging driver, which can then forward them to external systems (Fluentd, CloudWatch, etc.) for persistent storage.

**Part D -- Verifying with docker stats**:
```bash
docker stats --no-stream
```
This shows a one-time snapshot of CPU and memory usage for all running containers. You should see your API container staying within the 256MB limit.

---

## Academic Integrity

Plagiarism, falsification, or inappropriate use of AI tools will be treated as academic misconduct. Use of Generative AI is permitted for code production, but you must be able to explain all code and concepts in a follow-up interview. See the QMUL Academic Integrity policy for full details.
