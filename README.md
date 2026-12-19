
# AI-Powered Project Risk Management System (APPRM)

An AI-assisted project risk management platform designed to help teams organize projects, manage tasks and dependencies, identify potential delays, assess project risks, and support decision-making through risk analysis and recommendations.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Team Members](#team-members)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Run with Docker Compose](#run-with-docker-compose)
- [Deploy with Kubernetes](#deploy-with-kubernetes)
- [CI/CD Pipeline](#cicd-pipeline)
- [Agile Progress: Burndown and Velocity](#agile-progress-burndown-and-velocity)
- [Testing and Monitoring Evidence](#testing-and-monitoring-evidence)
- [Security Notes](#security-notes)
- [Project Links](#project-links)
- [Release](#release)

---

## Project Overview

APPRM is organized as a microservices-based project. Its service boundaries cover:

1. User authentication, authorization, and activity logging.
2. Project, milestone, task, and deadline management.
3. Task dependencies, workload analysis, and critical-path calculations.
4. AI-assisted delay prediction and risk assessment.
5. Recommendations, what-if simulations, anomaly detection, dashboards, and reports.

The repository contains five backend services, Docker configurations, Kubernetes deployment manifests, and an automated GitHub Actions workflow.

> **Implementation scope:** The current service entry points expose a basic `GET /` health/status endpoint. The repository also contains domain/service modules, but the presence of those modules alone does not establish that every business workflow is exposed through a complete public API or connected to persistent storage. Refer to the implementation and demonstration evidence when evaluating individual features.

---

## Team Members

| Team Member | Assigned Service | Main Responsibilities |
|---|---|---|
| **Abdelrahman Mahmoud** | `access-service` | Authentication, user access, roles, permissions, account lifecycle, and activity/audit logs. |
| **Mohamed Sedeek** | `project-service` | Project management, milestones, tasks, deadlines, assignments, and progress tracking. |
| **Omar Abdou** | `dependency-service` | Task dependencies, workload analysis, critical-path calculations, graph validation, and cycle detection. |
| **Mazen Essam** | `risk-ai` | AI-assisted delay prediction, risk assessment, explanations, and model evaluation. |
| **Loay Mohamed** | `reports-service` | Recommendations, what-if simulations, anomaly detection, dashboards, reports, and alerts. |

---

## System Architecture

The backend is organized into five independently built services.

```mermaid
flowchart TB
    User["Project Team / User"]
    User --> Access["Access Service"]
    User --> Project["Project Service"]
    User --> Dependency["Dependency Service"]
    User --> Risk["Risk AI Service"]
    User --> Reports["Reports Service"]

    Access --> AccessData["Authentication / RBAC Logic"]
    Project --> ProjectData["Project / Task Logic"]
    Dependency --> DependencyData["Dependency / Critical Path Logic"]
    Risk --> RiskData["Prediction / Risk Logic"]
    Reports --> ReportsData["Reports / Recommendation Logic"]
```

### Container and Deployment Architecture

```mermaid
flowchart TB
    Dev["Developer pushes to main"]
    Actions["GitHub Actions"]
    Tests["Unit Tests and Coverage"]
    Scan["SonarCloud Analysis"]
    Build["Build Docker Images"]
    Registry["GitHub Container Registry"]
    Approval["Manual Production Approval"]
    EC2["AWS EC2 Deployment"]
    K8s["Kubernetes Deployment"]

    Dev --> Actions
    Actions --> Tests
    Tests --> Scan
    Scan --> Build
    Build --> Registry
    Registry --> Approval
    Approval --> EC2
    Registry -. "Images can also be deployed using manifests" .-> K8s
```

The GitHub Actions workflow automates the EC2 deployment path. Kubernetes deployment is documented separately through the manifests in `k8s/`.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Backend APIs | Python, FastAPI, Uvicorn |
| Containerization | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Code Quality | SonarCloud |
| Container Registry | GitHub Container Registry (GHCR) |
| Cloud Deployment | AWS EC2 |
| Orchestration | Kubernetes, kubectl, Kustomize |
| Testing | Pytest, pytest-cov, HTTPX |
| Version Control | Git, GitHub |
| Project Management | Jira |

The repository's current deployment configuration should be treated as the source of truth for technologies that are actually configured and runnable. Database and frontend integrations should only be described as implemented when their code and deployment configuration are included and verified.

---

## Repository Structure

```text
AI-Powered-Project-Risk-Management/
│
├── access-service/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── main.py
│   └── tests/
│
├── project-service/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── main.py
│
├── dependency-service/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── main.py
│
├── risk-ai/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── main.py
│
├── reports-service/
│   ├── Dockerfile
│   ├── requirements.txt
│   └── main.py
│
├── .github/
│   └── workflows/
│       └── ci-cd.yml
│
├── deploy/
│   └── docker-compose.ec2.yml
│
├── k8s/
│   ├── deployment.yaml
│   └── kustomization.yaml
│
├── docker-compose.yml
├── Jenkinsfile
├── README_KUBERNETES.md
└── README.md
```

Additional source modules and test files may exist inside the individual service directories.

---

## Run with Docker Compose

### Prerequisites

- Docker Desktop or Docker Engine.
- Docker Compose.

### 1. Clone the repository

```bash
git clone https://github.com/AI-Powered-Project-Risk-Management/AI-Powered-Project-Risk-Management.git
cd AI-Powered-Project-Risk-Management
```

### 2. Build and start the services

```bash
docker compose up --build -d
```

### 3. Check running containers

```bash
docker compose ps
```

### 4. Access the service status endpoints

| Service | Local URL |
|---|---|
| Access Service | http://localhost:8001/ |
| Project Service | http://localhost:8002/ |
| Dependency Service | http://localhost:8003/ |
| Risk AI Service | http://localhost:8004/ |
| Reports Service | http://localhost:8005/ |

Each current service entry point exposes a basic root status endpoint.

### 5. Stop the services

```bash
docker compose down
```

To stop the services and remove their containers and network:

```bash
docker compose down --remove-orphans
```

---

## Deploy with Kubernetes

The repository includes Kubernetes manifests under `k8s/`.

### Prerequisites

- A running Kubernetes cluster.
- `kubectl` configured to access the cluster.
- The five service images available in GHCR.
- Image pull credentials if the GHCR packages are private.

### 1. Apply the manifests

From the repository root:

```bash
kubectl apply -k k8s/
```

### 2. Check deployments, pods, and services

```bash
kubectl get deployments -n apprm
kubectl get pods -n apprm
kubectl get services -n apprm
```

### 3. Check rollout status

```bash
kubectl rollout status deployment/access-service -n apprm
kubectl rollout status deployment/project-service -n apprm
kubectl rollout status deployment/dependency-service -n apprm
kubectl rollout status deployment/risk-ai -n apprm
kubectl rollout status deployment/reports-service -n apprm
```

### 4. Access a service locally

For example, to access the Access Service:

```bash
kubectl port-forward -n apprm service/access-service 8001:8000
```

Then open:

```text
http://127.0.0.1:8001/
```

### 5. Remove the deployment

```bash
kubectl delete -k k8s/
```

For GHCR authentication, troubleshooting, and additional deployment notes, see [README_KUBERNETES.md](README_KUBERNETES.md).

> **Current manifest scope:** The checked-in Kubernetes configuration defines five Deployments and five internal ClusterIP Services, with one replica configured per service. Do not assume that HPA, Ingress, database, Prometheus, or Grafana resources are included in these manifests.

---

## CI/CD Pipeline

The main automated pipeline is defined in:

`.github/workflows/ci-cd.yml`

It is triggered by:

- Pushes to `main`.
- Pull requests targeting `main`.
- Manual execution using `workflow_dispatch`.

### Pipeline Stages

| Stage | Description |
|---|---|
| Checkout | Retrieves the repository source code. |
| Unit Tests | Installs Python dependencies and runs the Access Service test suite using Pytest. |
| Coverage | Generates a test coverage report using `pytest-cov`. |
| Code Analysis | Runs SonarCloud analysis using the configured `SONAR_TOKEN` secret. |
| Docker Build | Builds Docker images for the five backend services. |
| GHCR Push | Publishes the service images to GitHub Container Registry. |
| Manual Approval | Uses the protected GitHub `production` environment before deployment. |
| EC2 Deployment | Connects to AWS EC2 over SSH, pulls the latest images, and restarts the services using Docker Compose. |
| Deployment Verification | Checks the five service endpoints on ports 8001–8005. |

### Required GitHub Configuration

The workflow expects the following repository or environment secrets:

- `SONAR_TOKEN`
- `EC2_HOST`
- `EC2_USER`
- `EC2_SSH_KEY`

The `production` environment must have the required reviewer protection configured for the manual approval step.

The workflow uses the GitHub-provided `GITHUB_TOKEN` to publish images to GHCR.

### Jenkins

A `Jenkinsfile` is also included. Its current stages are:

1. Checkout.
2. Access Service unit tests and coverage.
3. Access Service Docker image build.

The GitHub Actions workflow is the pipeline that includes the GHCR publishing and EC2 deployment stages.

---

## Agile Progress: Burndown and Velocity

The project uses Jira Scrum boards to manage the product backlog, sprint planning, progress tracking, and burndown reporting.

**Jira Board:**  
[APPRM Jira Board](https://abdelrahman-tem.atlassian.net/jira/software/projects/APPRM/boards/3/backlog)

### Project Planning Baseline

| Metric | Value |
|---|---:|
| Functional user stories | 40 |
| Functional story points | 209 SP |
| Non-functional requirement packages | 4 |
| Non-functional story points | 13 SP |
| Total baseline backlog | 222 SP |
| Planned duration | 18 sprints |
| Nominal sprint capacity | 12.5 SP |

### Sprint Plan and Velocity

The following table separates the original planned sprint scope from verified completed work.

| Sprint | Planned Story Points | Actual Completed SP | Ideal Remaining SP | Actual Status |
|---|---:|---:|---:|---|
| S01 | 10 | 10 | 209.67 | Completed |
| S02 | 16 | 16 | 197.33 | Completed |
| S03 | 8 | Not reported | 185.00 | Not verified |
| S04 | 10 | Not reported | 172.67 | Updated Jira backlog: 18 SP |
| S05 | 8 | Not reported | 160.33 | Updated Jira backlog: 8 SP |
| S06 | 13 | Not reported | 148.00 | Updated Jira backlog: 13 SP |
| S07 | 5 | Not reported | 135.67 | Not verified |
| S08 | 13 | Not reported | 123.33 | Not verified |
| S09 | 8 | Not reported | 111.00 | Not verified |
| S10 | 13 | Not reported | 98.67 | Not verified |
| S11 | 8 | Not reported | 86.33 | Not verified |
| S12 | 10 | Not reported | 74.00 | Not verified |
| S13 | 13 | Not reported | 61.67 | Not verified |
| S14 | 13 | Not reported | 49.33 | Not verified |
| S15 | 10 | Not reported | 37.00 | Not verified |
| S16 | 13 | Not reported | 24.67 | Not verified |
| S17 | 16 | Not reported | 12.33 | Not verified |
| S18 | 25 | Not reported | 0.00 | Not verified |

**Important:** Planned story points and ideal remaining points are based on the original project proposal. The latest Jira backlog evidence shows revised scope totals for Sprints 4–6. These revised values are reported separately and are not treated as completed velocity.

### Verified Sprint Velocity

| Metric | Result |
|---|---:|
| Sprint 1 actual velocity | 10 SP |
| Sprint 2 actual velocity | 16 SP |
| Total completed points | 26 SP |
| Average actual velocity | 13.0 SP/sprint |
| Remaining baseline scope | 196 SP |
| Required average for the remaining 16 planned sprints | 12.25 SP/sprint |

Both completed sprints reached zero remaining story points according to the PM2 Jira burndown evidence.

### Burndown Reporting

The proposal defines an ideal burndown baseline that decreases the original 222 SP backlog evenly across 18 sprints.

The PM2 submission documents actual completion for Sprints 1 and 2. The PM3 submission includes Jira burndown chart evidence for Sprints 1–6 and updated backlog screenshots.

Actual remaining points and completed velocity for later sprints must be taken from the corresponding Jira sprint reports. Planned values must not be interpreted as actual delivery.

### Sprint Evidence

- PM2: Sprint 1 and Sprint 2 burndown charts and completed velocity calculations.
- PM3: Jira burndown chart captures for Sprints 1–6 and updated backlog evidence.
- Jira: The live project board and sprint reports provide the latest sprint status.

---

## Testing and Monitoring Evidence

The project evidence collected during the previous milestones includes:

- Kubernetes deployment and pod status screenshots.
- Kubernetes scaling evidence.
- Rolling update and rollback evidence.
- Grafana monitoring dashboard screenshots.
- Prometheus alert-rule configuration evidence, including `ApprmServiceDown`.
- Jira burndown evidence for Sprints 1–6.

The current GitHub Actions test job runs the Access Service test suite:

```bash
python -m pytest access-service/tests --cov=access-service --cov-report=term-missing --cov-report=xml:coverage.xml
```

> Evidence screenshots and milestone reports should be included in the submission package when requested by the course instructor. A configured alert rule is not, by itself, proof that an alert was triggered.

---

## Security Notes

- Never commit passwords, API keys, SSH private keys, or access tokens.
- Configure GitHub Actions secrets through repository or environment settings.
- Use a strong, private JWT secret in deployment environments.
- Do not use development fallback secrets in production.
- Keep GHCR credentials outside source control.

---

## Project Links

| Resource | Link |
|---|---|
| GitHub Repository | [APPRM Repository](https://github.com/AI-Powered-Project-Risk-Management/AI-Powered-Project-Risk-Management) |
| Jira Board | [APPRM Jira Board](https://abdelrahman-tem.atlassian.net/jira/software/projects/APPRM/boards/3/backlog) |
| GitHub Actions | [Workflow Runs](https://github.com/AI-Powered-Project-Risk-Management/AI-Powered-Project-Risk-Management/actions) |
| Kubernetes Guide | [README_KUBERNETES.md](README_KUBERNETES.md) |
| Demo Video | Add the final team demo video link here after recording and uploading it. |

---

## Release

The final submission release is intended to be published on GitHub as:

**Version:** `v1.0.0`

The release should include the source-code ZIP archive corresponding to the tagged version.
