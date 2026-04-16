# SPC777 Take-Home Test: Containerized REST API Deployment

**Module:** SPC777 - Cloud Computing for AI
**Assessment Type:** Take-Home Technical Test

---

## Scenario

You have been hired as a cloud engineer by **WeatherWatch Ltd**, a startup building weather monitoring infrastructure. Your first task is to containerise their existing Python REST API, add a database layer, and orchestrate the entire stack using Docker Compose.

The API accepts weather station readings (temperature, humidity, wind speed) and stores them in a PostgreSQL database. A separate reporting service queries the database and produces daily summary statistics.

---

## Starting Code

You are provided with the following skeleton application in the `starter/` directory:

```
starter/
├── api/
│   ├── app.py              # Flask API with placeholder endpoints
│   └── requirements.txt    # Python dependencies (flask, psycopg2-binary)
├── reporter/
│   ├── report.py           # Script that queries DB and prints summaries
│   └── requirements.txt    # Python dependencies (psycopg2-binary)
└── init.sql                # Database schema (CREATE TABLE statements)
```

### `api/app.py` (skeleton)

```python
from flask import Flask, request, jsonify
import psycopg2
import os

app = Flask(__name__)

# TODO: Read database connection details from environment variables
# DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD

@app.route('/')
def index():
    return jsonify({"status": "WeatherWatch API running"})

@app.route('/readings', methods=['POST'])
def add_reading():
    # TODO: Implement - accept JSON with station_id, temperature, humidity, wind_speed
    # TODO: Insert into PostgreSQL database
    pass

@app.route('/readings', methods=['GET'])
def get_readings():
    # TODO: Implement - return recent readings from the database
    pass

@app.route('/readings/daily-summary', methods=['GET'])
def daily_summary():
    # TODO: Implement - return aggregated daily statistics
    # Hint: use the SQL query below to group by date:
    #   SELECT DATE(recorded_at) AS date,
    #          AVG(temperature) AS avg_temp,
    #          MAX(wind_speed) AS max_wind,
    #          AVG(humidity) AS avg_humidity
    #   FROM readings GROUP BY DATE(recorded_at) ORDER BY date DESC
    pass

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### `init.sql`

```sql
CREATE TABLE IF NOT EXISTS stations (
    station_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    location VARCHAR(200)
);

CREATE TABLE IF NOT EXISTS readings (
    reading_id SERIAL PRIMARY KEY,
    station_id INTEGER REFERENCES stations(station_id),
    temperature FLOAT,
    humidity FLOAT,
    wind_speed FLOAT,
    recorded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## Requirements

### Part A: Dockerfile for the API Service (20 marks)

1. Write a `Dockerfile` for the API service that:
   - Uses `python:3.9-slim` as the base image.
   - Sets the working directory to `/app`.
   - Copies `requirements.txt` and installs dependencies **before** copying the rest of the source code (explain in comments why this order matters).
   - Exposes port 5000.
   - Uses `CMD` to start the Flask application.

2. Write a second `Dockerfile` for the reporter service that:
   - Uses `python:3.9-alpine` as the base image.
   - Uses `WORKDIR` to set the working directory.
   - Uses `ENTRYPOINT` to set `python` as the executable and `CMD` to set `report.py` as the default argument. This means `docker run myreporter` executes `python report.py`, but `docker run myreporter report.py --verbose` would pass `--verbose` as an additional argument.

### Part B: Docker Compose Orchestration (30 marks)

3. Write a `docker-compose.yml` file that defines three services:
   - **`db`**: PostgreSQL 13 with a named volume for data persistence. The database password and name should be set via environment variables.
   - **`api`**: Built from your Dockerfile. Depends on `db`. Publishes port 8080 on the host mapped to 5000 in the container. Passes database connection details as environment variables.
   - **`reporter`**: Built from your reporter Dockerfile. Depends on `db`. Runs the report script once and exits (use `restart: "no"`).

4. Use a **named volume** for the database to ensure data survives container restarts.

5. Mount `init.sql` into the PostgreSQL container's `/docker-entrypoint-initdb.d/` directory so that the database schema is created automatically when the container starts for the first time.

### Part C: Complete the Application (25 marks)

6. Complete the three `TODO` endpoints in `app.py` so that:
   - `POST /readings` accepts a JSON payload and inserts a reading into the database.
   - `GET /readings` returns the 50 most recent readings as JSON.
   - `GET /readings/daily-summary` returns aggregated statistics grouped by date (use the SQL hint provided in the skeleton code).

7. Complete `report.py` to:
   - Connect to the database and print a formatted daily summary to stdout.

### Part D: Testing and Documentation (15 marks)

8. Include a `.dockerignore` file that excludes `.git`, `__pycache__`, `.env`, and any other unnecessary files.

9. Write a `README.md` that includes:
   - Instructions to build and run the stack (`docker compose up -d`).
   - Example `curl` commands to test each API endpoint.
   - A brief explanation of why the Dockerfile copies `requirements.txt` before the source code.
   - An explanation of the difference between `ENTRYPOINT` and `CMD` in the reporter Dockerfile.

### Part E: Version Control (10 marks)

10. Use Git throughout the assignment:
    - Make **at least 5 meaningful commits** with descriptive messages.
    - Include a `.gitignore` file appropriate for a Python project.

---

## Deliverables

Submit a Git repository containing:

```
.
├── api/
│   ├── app.py
│   ├── Dockerfile
│   └── requirements.txt
├── reporter/
│   ├── report.py
│   ├── Dockerfile
│   └── requirements.txt
├── init.sql
├── docker-compose.yml
├── .dockerignore
├── .gitignore
├── README.md
└── .git/          # Must include git history
```

---

## Marking Scheme

| Component | Marks |
|-----------|-------|
| Part A: Dockerfiles (layer caching, ENTRYPOINT vs CMD) | 20 |
| Part B: Docker Compose (services, volumes, init mount) | 30 |
| Part C: Application completeness and correctness | 25 |
| Part D: Testing documentation and configuration | 15 |
| Part E: Version control and commit quality | 10 |
| **Total** | **100** |

---

## References and Hints

### Course Material
- **Session 2** (Creating Custom Images): Dockerfile instructions (`FROM`, `WORKDIR`, `COPY`, `RUN`, `CMD`, `ENTRYPOINT`, `EXPOSE`), layer caching, `.dockerignore`.
- **Session 3** (Managing Containers): Named volumes, bind mounts, read-only mounts, `docker logs`.
- **Session 4** (Docker Compose): `docker-compose.yml` structure, `depends_on`, environment variables, service networking by name.

### Official Documentation
- **Dockerfile reference**: https://docs.docker.com/engine/reference/builder/
- **Docker Compose file reference**: https://docs.docker.com/compose/compose-file/
- **ENTRYPOINT vs CMD**: https://docs.docker.com/engine/reference/builder/#understand-how-cmd-and-entrypoint-interact
- **PostgreSQL Docker image**: https://hub.docker.com/_/postgres -- explains `/docker-entrypoint-initdb.d/` for automatic schema loading.

### O'Reilly (via QMUL Library)
- *Docker Deep Dive* by Nigel Poulton -- Chapters 6 (Images) and 7 (Dockerfiles).
- *Learn Docker in a Month of Lunches* by Elton Stoneman -- Chapter 6 (Multi-container apps with Compose).

### Hints

**Part A -- Layer caching**: The key insight is that Docker caches each layer. If `requirements.txt` hasn't changed, the `pip install` layer is reused. If you copy all source code first, any change to any file invalidates the pip install layer.

**Part A -- ENTRYPOINT vs CMD**:
```dockerfile
# ENTRYPOINT sets the executable (not easily overridden)
ENTRYPOINT ["python"]
# CMD provides default arguments (overridden by docker run args)
CMD ["report.py"]
```
Running `docker run myreporter` executes `python report.py`. Running `docker run myreporter --help` executes `python --help`.

**Part B -- PostgreSQL init scripts**: The official `postgres` image runs any `.sql` or `.sh` files found in `/docker-entrypoint-initdb.d/` on first container start. Mount your `init.sql` there:
```yaml
volumes:
  - ./init.sql:/docker-entrypoint-initdb.d/init.sql
```

**Part C -- Connecting to the database**: Use the Docker Compose service name as the hostname. In your `app.py`, set `DB_HOST=db` (the name of the database service in your Compose file). Docker Compose automatically creates a network where services can reach each other by name.

---

## Academic Integrity

Plagiarism, falsification, or inappropriate use of AI tools will be treated as academic misconduct. Use of Generative AI is permitted for code production, but you must be able to explain all code and concepts in a follow-up interview. See the QMUL Academic Integrity policy for full details.
