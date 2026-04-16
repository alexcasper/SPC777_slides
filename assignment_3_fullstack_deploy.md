# SPC777 Take-Home Test: Multi-Tier Web Application with Docker Compose

**Module:** SPC777 - Cloud Computing for AI
**Assessment Type:** Take-Home Technical Test

---

## Scenario

You are a DevOps engineer at **BookShelf Online**, a company building a book review platform. Your task is to containerise a three-tier web application using Docker and Docker Compose, and then provision the Google Cloud infrastructure to host it using Terraform.

The application has three components:
- **Frontend**: A static HTML/Nginx site that displays book reviews.
- **Backend API**: A Python Flask application that serves a REST API for managing books and reviews.
- **Database**: PostgreSQL storing books and reviews.

---

## Starting Code

You are provided with the following skeleton in the `starter/` directory:

```
starter/
├── frontend/
│   ├── index.html          # Basic HTML page (complete)
│   └── style.css           # Stylesheet (complete)
├── api/
│   ├── app.py              # Flask API with placeholder endpoints
│   └── requirements.txt    # flask, psycopg2-binary
└── schema.sql              # Database creation script with sample data
```

### `schema.sql`

```sql
CREATE TABLE IF NOT EXISTS books (
    book_id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    author VARCHAR(255) NOT NULL,
    published_year INTEGER
);

CREATE TABLE IF NOT EXISTS reviews (
    review_id SERIAL PRIMARY KEY,
    book_id INTEGER REFERENCES books(book_id),
    reviewer_name VARCHAR(100),
    rating INTEGER CHECK (rating >= 1 AND rating <= 5),
    comment TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO books (title, author, published_year) VALUES
    ('1984', 'George Orwell', 1949),
    ('Dune', 'Frank Herbert', 1965),
    ('Neuromancer', 'William Gibson', 1984);
```

### `api/app.py` (skeleton)

```python
from flask import Flask, request, jsonify
import psycopg2
import os

app = Flask(__name__)

def get_db_connection():
    return psycopg2.connect(
        host=os.environ.get("DB_HOST", "localhost"),
        port=os.environ.get("DB_PORT", "5432"),
        dbname=os.environ.get("DB_NAME", "bookshelf"),
        user=os.environ.get("DB_USER", "postgres"),
        password=os.environ.get("DB_PASSWORD", "secret")
    )

@app.route('/api/books', methods=['GET'])
def get_books():
    # TODO: Return all books as JSON
    pass

@app.route('/api/books', methods=['POST'])
def add_book():
    # TODO: Accept JSON with title, author, published_year
    # TODO: Insert into the database and return the new book
    pass

@app.route('/api/reviews/<int:book_id>', methods=['GET'])
def get_reviews(book_id):
    # TODO: Return all reviews for the given book_id
    pass

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

---

## Requirements

### Part A: Dockerfiles (25 marks)

1. **Frontend Dockerfile** (`frontend/Dockerfile`):
   - Use `nginx:alpine` as the base image.
   - Copy `index.html` and `style.css` into the appropriate Nginx directory (`/usr/share/nginx/html/`).
   - Expose port 80.

2. **Backend Dockerfile** (`api/Dockerfile`):
   - Use `python:3.9-slim` as the base image.
   - Install dependencies from `requirements.txt` in a separate layer (before copying source code).
   - Create a non-root user (`appuser`) and switch to it before the `CMD` instruction.
   - Expose port 5000.

3. Include a `.dockerignore` file at the project root that excludes `.git`, `*.tf`, `*.tfvars`, `.terraform/`, and `.env`.

### Part B: Docker Compose (25 marks)

4. Write a `docker-compose.yml` that defines three services:

   | Service | Image / Build | Host Ports | Depends On | Environment | Volumes |
   |---------|--------------|------------|------------|-------------|---------|
   | `frontend` | Build from `./frontend` | `80:80` | None | None | None |
   | `backend` | Build from `./api` | `5000:5000` | `database` | `DB_HOST=database`, `DB_PORT=5432`, `DB_NAME=bookshelf`, `DB_USER=postgres`, `DB_PASSWORD=secret` | None |
   | `database` | `postgres:13` | None (internal only) | None | `POSTGRES_DB=bookshelf`, `POSTGRES_PASSWORD=secret` | Named volume `db-data` mounted to `/var/lib/postgresql/data` |

5. Mount `schema.sql` into `/docker-entrypoint-initdb.d/` so the schema and sample data are loaded on first start.

### Part C: Complete the API (20 marks)

6. Complete the three `TODO` endpoints in `app.py`:
   - `GET /api/books` returns all books as JSON.
   - `POST /api/books` accepts JSON and inserts a new book, returning it with the generated `book_id`.
   - `GET /api/reviews/<book_id>` returns all reviews for a given book.

### Part D: Terraform Infrastructure (20 marks)

7. Create a Terraform configuration to provision a single GCP compute instance for hosting:

   **`main.tf`**:
   - Google Cloud provider (project ID and region as variables).
   - A compute instance (`app-server`) in the default VPC:
     - Machine type: use a variable (default `f1-micro`).
     - Zone: use a variable (default `europe-west2-a`).
     - Boot disk: `debian-cloud/debian-11`.
     - External IP via `access_config`.

   **`firewall.tf`**:
   - Allow SSH (port 22) to the instance.
   - Allow HTTP (port 80) to the instance.

   **`variables.tf`** and **`outputs.tf`**:
   - Variables for `project_id`, `region`, `zone`, `machine_type`.
   - Output the instance's external IP.

8. Add a `.gitignore` for Terraform (`.terraform/`, `*.tfstate*`, `*.tfvars`).

### Part E: Documentation and Version Control (10 marks)

9. Write a `README.md` that includes:
   - Instructions to run locally with `docker compose up`.
   - Example `curl` commands to test the API endpoints.
   - Instructions to provision infrastructure with Terraform.
   - Explanation of why `depends_on` is used for the backend service and what would happen without it.

10. Use Git with **at least 5 commits** showing clear stages of work.

---

## Deliverables

```
.
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── Dockerfile
├── api/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── schema.sql
├── docker-compose.yml
├── .dockerignore
├── main.tf
├── firewall.tf
├── variables.tf
├── outputs.tf
├── .gitignore
├── README.md
└── .git/
```

---

## Marking Scheme

| Component | Marks |
|-----------|-------|
| Part A: Dockerfiles (frontend Nginx, backend with non-root user) | 25 |
| Part B: Docker Compose (services, volumes, init script) | 25 |
| Part C: API endpoint completeness and correctness | 20 |
| Part D: Terraform (compute instance, firewall, variables/outputs) | 20 |
| Part E: Documentation, commit quality, .gitignore | 10 |
| **Total** | **100** |

---

## References and Hints

### Course Material
- **Session 2** (Creating Custom Images): Dockerfile instructions, non-root users, layer caching.
- **Session 4** (Docker Compose): Multi-service YAML, `depends_on`, service networking, named volumes.
- **Session 3** (Terraform Implementation): Provider, compute instances, firewall rules, variables and outputs.

### Official Documentation
- **Nginx Alpine Docker image**: https://hub.docker.com/_/nginx -- documents the default HTML directory at `/usr/share/nginx/html/`.
- **Docker Compose file reference**: https://docs.docker.com/compose/compose-file/
- **Non-root user in Dockerfile**: https://docs.docker.com/develop/develop-images/instructions/#user
- **PostgreSQL Docker image**: https://hub.docker.com/_/postgres -- explains `/docker-entrypoint-initdb.d/` for init scripts.
- **Terraform Google Provider**: https://registry.terraform.io/providers/hashicorp/google/latest/docs

### O'Reilly (via QMUL Library)
- *Docker Deep Dive* by Nigel Poulton -- Chapters 6 (Images) and 7 (Dockerfiles).
- *Terraform: Up & Running* by Yevgeniy Brikman -- Chapter 2 (Deploying Your First Server).

### Hints

**Part A -- Frontend Dockerfile**: The `nginx:alpine` image serves files from `/usr/share/nginx/html/` by default. You just need to COPY your files there:
```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
COPY style.css /usr/share/nginx/html/
EXPOSE 80
```

**Part A -- Non-root user**:
```dockerfile
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
```
The `-S` flag creates a system user (no home directory, no password), which is appropriate for containers.

**Part B -- depends_on**: Without `depends_on: ["database"]`, the backend container might start before PostgreSQL is ready. The Flask app would fail to connect. `depends_on` ensures the database container is at least started first. Note: it doesn't wait for PostgreSQL to be *ready to accept connections* -- just that the container has started.

**Part D -- Terraform default VPC**: For this assignment, you can use the default VPC (no need to create a custom one). Simply omit the `subnetwork` field in the `network_interface` block and Terraform will use the default VPC for your region:
```hcl
network_interface {
  access_config {}   # Gives the instance an external IP
}
```

---

## Academic Integrity

Plagiarism, falsification, or inappropriate use of AI tools will be treated as academic misconduct. Use of Generative AI is permitted for code production, but you must be able to explain all code and concepts in a follow-up interview. See the QMUL Academic Integrity policy for full details.
