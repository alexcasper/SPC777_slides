# SPC777 Take-Home Test: Infrastructure as Code for a Cloud Application

**Module:** SPC777 - Cloud Computing for AI
**Assessment Type:** Take-Home Technical Test

---

## Scenario

You are a cloud engineer at **DataPipeline Corp**, a company that processes environmental sensor data on Google Cloud Platform. Your team lead has asked you to provision the entire cloud infrastructure using **Terraform**, following Infrastructure as Code best practices.

The infrastructure must support a web application that collects sensor data from IoT devices, stores it, and serves a dashboard to end users. Security is critical: the database must not be accessible from the public internet.

---

## Architecture Overview

You must provision the following resources on GCP:

```
┌─────────────────────────────────────────────────┐
│                   Custom VPC                     │
│                                                  │
│  ┌──────────────────┐  ┌──────────────────────┐ │
│  │  Public Subnet    │  │  Private Subnet       │ │
│  │  10.0.1.0/24     │  │  10.0.2.0/24         │ │
│  │                   │  │                       │ │
│  │  ┌─────────────┐ │  │  ┌─────────────────┐ │ │
│  │  │  Web Server  │ │  │  │  Database Node   │ │ │
│  │  │  (Compute)   │ │  │  │  (Compute)       │ │ │
│  │  │  + Public IP │ │  │  │  Internal IP only│ │ │
│  │  └─────────────┘ │  │  └─────────────────┘ │ │
│  └──────────────────┘  └──────────────────────┘ │
│                                                  │
│  Firewall Rules:                                 │
│  - Allow SSH (22) to web server from anywhere    │
│  - Allow HTTP (80) to web server from anywhere   │
│  - Allow PostgreSQL (5432) from public subnet    │
│    to private subnet only                        │
└─────────────────────────────────────────────────┘
```

---

## Requirements

### Part A: Provider and VPC Configuration (25 marks)

1. Create a Terraform configuration file (`main.tf`) that:
   - Configures the Google Cloud provider with a variable for the project ID and region (`europe-west2`).
   - Creates a **custom-mode VPC** (with `auto_create_subnetworks = false`).
   - Creates a **public subnet** (`10.0.1.0/24`) and a **private subnet** (`10.0.2.0/24`).

2. Create a `variables.tf` file that defines variables for:
   - `project_id` (string, no default - must be provided)
   - `region` (string, default `"europe-west2"`)
   - `zone` (string, default `"europe-west2-a"`)
   - `machine_type` (string, default `"f1-micro"`)

3. Create an `outputs.tf` file that outputs:
   - The VPC name.
   - The public subnet ID.
   - The private subnet ID.

### Part B: Firewall Rules (20 marks)

4. Create firewall rules in Terraform (`firewall.tf`):

   a. **`allow-ssh`**: Allow inbound TCP port 22 from `0.0.0.0/0` to instances with the tag `"public-web"`.

   b. **`allow-http`**: Allow inbound TCP port 80 from `0.0.0.0/0` to instances with the tag `"public-web"`.

   c. **`allow-internal-db`**: Allow TCP port 5432 from `10.0.1.0/24` (public subnet) to instances with the tag `"private-db"`.

   d. Add a comment in your firewall configuration explaining: *What is the default ingress behaviour in a GCP VPC? Would an external user be able to reach the database node even without an explicit deny rule? Why or why not?*

### Part C: Compute Instances (25 marks)

5. Create two compute instances:

   **Web Server (`web-node`)**:
   - Machine type: use the `machine_type` variable.
   - Zone: use the `zone` variable.
   - Tags: `["public-web"]`
   - Boot disk: `debian-cloud/debian-11`
   - Network interface: attached to the **public subnet** with an `access_config` block (ephemeral public IP).

   **Database Node (`db-node`)**:
   - Machine type: use the `machine_type` variable.
   - Zone: use the `zone` variable.
   - Tags: `["private-db"]`
   - Boot disk: `debian-cloud/debian-11`
   - Network interface: attached to the **private subnet** with **no** `access_config` block.

6. Add the web server's external IP to `outputs.tf`. Explain in a comment what happens when you omit the `access_config` block from a compute instance's network interface.

### Part D: Remote State and Variables (20 marks)

7. Create a `terraform.tfvars` file with placeholder values:
   ```
   project_id   = "YOUR_PROJECT_ID"
   region       = "europe-west2"
   zone         = "europe-west2-a"
   machine_type = "f1-micro"
   ```

8. Add a comment in `main.tf` (or a separate file) showing how you would configure a **Google Cloud Storage backend** for remote state. The configuration should include:
   - A GCS bucket name (as a variable)
   - A prefix for the state file path
   - A comment explaining the benefits of remote state over local state

9. Create a `.gitignore` that excludes:
   - `terraform.tfvars` (contains project-specific values)
   - `.terraform/` directory
   - `terraform.tfstate` and `terraform.tfstate.backup`
   - Any `.tfvars` files

### Part E: Version Control and Documentation (10 marks)

10. Write a `README.md` containing:
    - A description of the architecture.
    - Step-by-step instructions to deploy (`terraform init`, `terraform plan`, `terraform apply`).
    - Instructions to tear down (`terraform destroy`).
    - An explanation of the security model (why the database is in a private subnet).

11. Make **at least 5 meaningful commits** throughout your work.

---

## Deliverables

```
.
├── main.tf              # Provider, VPC, subnets, instances
├── variables.tf         # Input variables
├── outputs.tf           # Output values
├── firewall.tf          # Firewall rules
├── backend.tf           # Remote state configuration (commented template)
├── terraform.tfvars     # Variable values (with placeholder project ID)
├── .gitignore
├── README.md
└── .git/                # Must include git history
```

---

## Marking Scheme

| Component | Marks |
|-----------|-------|
| Part A: Provider, VPC, subnets, variables, outputs | 25 |
| Part B: Firewall rules with correct sources, targets, and comments | 20 |
| Part C: Compute instances with correct networking configuration | 25 |
| Part D: tfvars, remote state template, .gitignore | 20 |
| Part E: Version control and documentation | 10 |
| **Total** | **100** |

---

## References and Hints

### Course Material
- **Session 3** (Cloud Networking): Custom VPCs, subnets, security groups and firewall rules, public vs private tiers, tags.
- **Session 3** (Terraform Implementation): Provider configuration, `google_compute_network`, `google_compute_subnetwork`, `google_compute_firewall`, `google_compute_instance`, `access_config` block.
- **Session 5** (Terraform State Management): Local vs remote state, GCS backend configuration, state locking.
- **Session 5** (Terraform Modules): Module structure, variables, outputs (useful context for understanding file organisation).

### Official Documentation
- **Terraform Google Provider**: https://registry.terraform.io/providers/hashicorp/google/latest/docs
- **`google_compute_network`**: https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_network
- **`google_compute_subnetwork`**: https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_subnetwork
- **`google_compute_firewall`**: https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_firewall
- **`google_compute_instance`**: https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/compute_instance
- **GCS Backend**: https://developer.hashicorp.com/terraform/language/backend/gcs
- **GCP VPC Firewall Rules**: https://cloud.google.com/vpc/docs/firewalls

### O'Reilly (via QMUL Library)
- *Terraform: Up & Running* by Yevgeniy Brikman -- Chapters 2 (Deploying Your First Server) and 3 (Managing Terraform State).
- *Infrastructure as Code* by Kief Morris -- Chapter 4 (Defining Infrastructure).

### Hints

**Part B -- GCP default firewall behaviour**: GCP VPCs have implied rules: all ingress is **denied** by default, and all egress is **allowed** by default. This means even without an explicit deny rule, no external traffic can reach your database node unless you create an allow rule. Think about why this matters for the `private-db` tagged instances.

**Part C -- Omitting `access_config`**: When you include an `access_config {}` block (even empty), GCP assigns an ephemeral external IP. When you omit the entire block, the instance gets only an internal IP and is unreachable from the internet. This is how you create a "private" instance.

**Part D -- Remote state template**: Your commented backend block should look like:
```hcl
# terraform {
#   backend "gcs" {
#     bucket  = "my-terraform-state-bucket"
#     prefix  = "terraform/state"
#   }
# }
# Benefits of remote state:
# 1. Team collaboration - multiple engineers can work on the same infrastructure
# 2. State locking - prevents concurrent modifications that could corrupt state
# 3. State protection - state is stored in a reliable, backed-up location
```

**Terraform workflow reminder**:
```bash
terraform init          # Download providers and modules
terraform plan          # Preview changes
terraform apply         # Apply changes (prompts for confirmation)
terraform destroy       # Remove all managed infrastructure
```

---

## Academic Integrity

Plagiarism, falsification, or inappropriate use of AI tools will be treated as academic misconduct. Use of Generative AI is permitted for code production, but you must be able to explain all code and concepts in a follow-up interview. See the QMUL Academic Integrity policy for full details.
