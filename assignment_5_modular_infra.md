# SPC777 Take-Home Test: Multi-Environment Cloud Infrastructure with Terraform

**Module:** SPC777 - Cloud Computing for AI
**Assessment Type:** Take-Home Technical Test

---

## Scenario

You are a platform engineer at **CloudRetail Inc.**, an e-commerce company migrating to Google Cloud Platform. Your team has decided to use **Terraform modules** so that infrastructure can be consistently reproduced across multiple environments (development, staging, production).

Your task is to design reusable Terraform modules for networking and compute, then compose them into a complete environment. You will also write a small Docker container that initialises a database with sample data.

---

## Architecture Overview

```
┌──────────────────────────────────────────────────────────────┐
│                     Environment (e.g. "dev")                 │
│                                                              │
│  ┌───────────────────┐  ┌────────────────┐                  │
│  │ Module: network    │  │ Module: compute │                  │
│  │                    │  │                 │                  │
│  │ - VPC              │  │ - Web Server    │                  │
│  │ - Public Subnet    │  │   (public IP)   │                  │
│  │ - Private Subnet   │  │ - DB Server     │                  │
│  │ - Firewall Rules   │  │   (internal IP) │                  │
│  └───────────────────┘  └────────────────┘                  │
│                                                              │
│  Docker Container (runs separately):                         │
│  - Python script that seeds sample product data into the DB  │
└──────────────────────────────────────────────────────────────┘
```

---

## Requirements

### Part A: Network Module (25 marks)

1. Create a reusable Terraform module at `modules/network/`:

   **`modules/network/main.tf`**:
   - Creates a custom-mode VPC (name passed via variable).
   - Creates two subnets: one public and one private (CIDR ranges passed via variables).
   - Creates firewall rules:
     - Allow SSH (port 22) and HTTP (port 80) from the internet to instances tagged `"public-web"`.
     - Allow PostgreSQL (port 5432) from the public subnet CIDR to instances tagged `"private-db"`.

   **`modules/network/variables.tf`**:
   - `vpc_name` (string)
   - `public_subnet_cidr` (string, default `"10.0.1.0/24"`)
   - `private_subnet_cidr` (string, default `"10.0.2.0/24"`)
   - `region` (string)

   **`modules/network/outputs.tf`**:
   - `vpc_name`
   - `public_subnet_id`
   - `private_subnet_id`

### Part B: Compute Module (20 marks)

2. Create a reusable Terraform module at `modules/compute/`:

   **`modules/compute/main.tf`**:
   - Creates a single compute instance.
   - Accepts the subnet ID, instance name, machine type, zone, and tags as variables.

   **`modules/compute/variables.tf`**:
   - `instance_name` (string)
   - `machine_type` (string, default `"f1-micro"`)
   - `zone` (string)
   - `subnet_id` (string)
   - `tags` (list of strings, default `[]`)
   - `assign_public_ip` (bool, default `true`)

   **`modules/compute/outputs.tf`**:
   - `instance_id`
   - `external_ip` (the ephemeral public IP, or a comment explaining it will be empty if no public IP)

   **Note**: For the `assign_public_ip` variable, you may handle this by creating two separate resource blocks (one with `access_config` and one without) using the `count` meta-argument, or by documenting in a comment that when `assign_public_ip` is false, the `access_config` block should be removed. Either approach is acceptable.

### Part C: Root Configuration and Environments (30 marks)

3. Create the root Terraform configuration that uses your modules:

   **`main.tf`** (root):
   - Call the `network` module with appropriate values.
   - Call the `compute` module **twice**:
     - Once for a web server (public subnet, public IP, tags: `["public-web"]`).
     - Once for a database server (private subnet, no public IP, tags: `["private-db"]`).

   **`variables.tf`** (root):
   - `project_id` (string, no default)
   - `region` (string, default `"europe-west2"`)
   - `zone` (string, default `"europe-west2-a"`)
   - `environment` (string, default `"dev"`)

   **`outputs.tf`** (root):
   - Web server external IP.
   - Database server name and zone.
   - VPC name.

4. Create two `.tfvars` files for different environments:

   **`dev.tfvars`**:
   ```hcl
   project_id  = "YOUR_PROJECT_ID"
   region      = "europe-west2"
   zone        = "europe-west2-a"
   environment = "dev"
   ```

   **`prod.tfvars`**:
   ```hcl
   project_id  = "YOUR_PROJECT_ID"
   region      = "europe-west2"
   zone        = "europe-west2-a"
   environment = "prod"
   ```

5. Add a comment in your root configuration explaining how you would use `terraform workspace` or separate `.tfvars` files to manage deployments to dev vs prod without accidentally modifying the wrong environment.

6. Add a `backend.tf` with a **commented-out** GCS backend configuration. Include comments explaining two benefits of remote state over local state.

### Part D: Docker Database Initialisation Container (15 marks)

7. Create a Docker-based database seed tool:

   **`db-init/Dockerfile`**:
   - Use `python:3.9-slim` as the base image.
   - Copy `requirements.txt` and install dependencies.
   - Copy `seed.py` into the container.
   - Use `ENTRYPOINT` to run `python seed.py`.

   **`db-init/seed.py`**:
   - Reads connection details from environment variables: `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`.
   - Connects to PostgreSQL.
   - Creates a `products` table: `id` (serial primary key), `name` (varchar), `price` (float), `stock` (integer).
   - Inserts 5 sample products.
   - Prints a confirmation message.
   - Handles connection errors with a try/except that prints a meaningful message.

   **`db-init/requirements.txt`**:
   ```
   psycopg2-binary
   ```

8. In the README, provide instructions to build and run this container, including the `docker run` command with the correct `-e` flags for each environment variable.

### Part E: Documentation and Version Control (10 marks)

9. Write a `README.md` that includes:
   - An architecture overview explaining the modular design and why modules are useful.
   - Instructions to deploy: `terraform init`, `terraform plan -var-file=dev.tfvars`, `terraform apply -var-file=dev.tfvars`.
   - How to preview prod changes: `terraform plan -var-file=prod.tfvars`.
   - Instructions to build and run the Docker db-init container.
   - A brief comparison of local vs remote Terraform state.

10. Make **at least 5 meaningful commits** showing progression: modules first, then root configuration, then Docker tooling, then documentation.

---

## Deliverables

```
.
├── modules/
│   ├── network/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── compute/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
├── db-init/
│   ├── Dockerfile
│   ├── seed.py
│   └── requirements.txt
├── main.tf
├── backend.tf
├── variables.tf
├── outputs.tf
├── dev.tfvars
├── prod.tfvars
├── .gitignore
├── README.md
└── .git/
```

---

## Marking Scheme

| Component | Marks |
|-----------|-------|
| Part A: Network module (VPC, subnets, firewall, outputs) | 25 |
| Part B: Compute module (variables, outputs, public IP handling) | 20 |
| Part C: Root configuration, environment files, remote state comments | 30 |
| Part D: Docker database initialisation container with error handling | 15 |
| Part E: Documentation and version control | 10 |
| **Total** | **100** |

---

## References and Hints

### Course Material
- **Session 3** (Cloud Networking): Custom VPCs, subnets, firewall rules with tags, public vs private tiers, `access_config`.
- **Session 3** (Terraform Implementation): Provider config, `google_compute_network`, `google_compute_subnetwork`, `google_compute_firewall`, `google_compute_instance`.
- **Session 5** (Terraform Modules): Module structure (`main.tf`, `variables.tf`, `outputs.tf`), calling modules with `module` blocks, passing inputs and using outputs.
- **Session 5** (Terraform State Management): Local vs remote state, GCS backend, `.tfvars` files for environment management.

### Official Documentation
- **Terraform Modules**: https://developer.hashicorp.com/terraform/language/modules -- explains module structure, `source` paths, input variables, and output values.
- **Module block**: https://developer.hashicorp.com/terraform/language/modules/syntax
- **Terraform Google Provider**: https://registry.terraform.io/providers/hashicorp/google/latest/docs
- **GCS Backend**: https://developer.hashicorp.com/terraform/language/backend/gcs
- **Terraform Workspaces**: https://developer.hashicorp.com/terraform/language/state/workspaces
- **Docker ENTRYPOINT**: https://docs.docker.com/engine/reference/builder/#entrypoint

### O'Reilly (via QMUL Library)
- *Terraform: Up & Running* by Yevgeniy Brikman -- Chapter 4 (Creating Reusable Infrastructure with Modules).
- *Infrastructure as Code* by Kief Morris -- Chapter 4 (Defining Infrastructure).

### Hints

**Module structure**: A module is just a directory with `.tf` files. The root configuration calls it using a `module` block:
```hcl
module "network" {
  source          = "./modules/network"
  vpc_name        = "my-vpc"
  public_subnet_cidr  = "10.0.1.0/24"
  private_subnet_cidr = "10.0.2.0/24"
  region          = var.region
}
```
The module's `outputs.tf` makes values available to the root: `module.network.vpc_name`, `module.network.public_subnet_id`, etc.

**Part B -- Handling assign_public_ip**: The simplest approach is to write a single compute resource that always includes `access_config {}`, and add a comment explaining that for private instances the `access_config` block should be removed. Alternatively, you can use `count`:
```hcl
resource "google_compute_instance" "with_ip" {
  count = var.assign_public_ip ? 1 : 0
  # ... includes access_config {}
}

resource "google_compute_instance" "without_ip" {
  count = var.assign_public_ip ? 0 : 1
  # ... no access_config
}
```
Either approach is acceptable for this assignment.

**Part C -- Using module outputs**: When calling the compute module, pass the subnet IDs from the network module:
```hcl
module "web_server" {
  source     = "./modules/compute"
  instance_name = "web-node"
  subnet_id  = module.network.public_subnet_id
  tags       = ["public-web"]
  # ...
}

module "db_server" {
  source     = "./modules/compute"
  instance_name = "db-node"
  subnet_id  = module.network.private_subnet_id
  tags       = ["private-db"]
  assign_public_ip = false
  # ...
}
```

**Part D -- Docker ENTRYPOINT for db-init**:
```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY seed.py .
ENTRYPOINT ["python", "seed.py"]
```
Run it with: `docker run --rm -e DB_HOST=10.0.2.3 -e DB_NAME=taskmaster -e DB_USER=postgres -e DB_PASSWORD=secret db-init`

**Part C -- Environment management with tfvars**: Using separate `.tfvars` files is the simplest approach:
```bash
# Deploy to dev
terraform apply -var-file=dev.tfvars

# Preview what would change in prod
terraform plan -var-file=prod.tfvars

# IMPORTANT: never run apply without specifying which tfvars!
```

---

## Academic Integrity

Plagiarism, falsification, or inappropriate use of AI tools will be treated as academic misconduct. Use of Generative AI is permitted for code production, but you must be able to explain all code and concepts in a follow-up interview. See the QMUL Academic Integrity policy for full details.
