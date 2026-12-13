# Account Service

[![CI Build](https://github.com/HafizSyedAhmedAli/devops-capstone-project/actions/workflows/ci-build.yaml/badge.svg)](https://github.com/HafizSyedAhmedAli/devops-capstone-project/actions/workflows/ci-build.yaml)
[![Python 3.9](https://img.shields.io/badge/Python-3.9-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

A RESTful microservice for managing customer accounts, built test-first with Flask and PostgreSQL, containerized with Docker, and deployed to OpenShift through a Tekton pipeline.

## Highlights

- **REST API** with full create, read, update, delete and list operations
- **Test-driven development**: 25 `nosetests` tests with 94% line coverage
- **Security headers and HTTPS enforcement** through Flask-Talisman
- **Container image** on `python:3.9-slim`, served by Gunicorn as a non-root user
- **Kubernetes/OpenShift** Deployment (3 replicas) and Service, with database credentials read from a Secret
- **CI** with GitHub Actions and **CD** with Tekton

## Architecture

```mermaid
flowchart LR
    client([Client]) -->|HTTPS| svc[Service<br/>:8080]
    subgraph cluster [OpenShift cluster]
        svc --> pods[accounts Deployment<br/>3 replicas<br/>Gunicorn + Flask]
        pods -->|SQLAlchemy| db[(PostgreSQL)]
        secret[/Secret: postgresql/] -.->|env vars| pods
    end
```

The code keeps persistence and HTTP handling separate:

| Path | Responsibility |
|------|----------------|
| `service/routes.py` | REST endpoints |
| `service/models.py` | `Account` model, serialization and validation |
| `service/common/` | JSON error handlers, logging, status codes, CLI commands |
| `service/config.py` | Environment-based configuration |
| `tests/` | Route, model and CLI tests, plus a `factory_boy` data factory |
| `deploy/` | Kubernetes/OpenShift manifests |
| `tekton/` | Pipeline, tasks and workspace volume claim |

## REST API

| Method | Endpoint | Description | Success | Errors |
|--------|----------|-------------|---------|--------|
| `GET` | `/` | Service name and version | `200` | |
| `GET` | `/health` | Health check | `200` | |
| `POST` | `/accounts` | Create an account | `201` + `Location` header | `400`, `415` |
| `GET` | `/accounts` | List all accounts | `200` | |
| `GET` | `/accounts/<id>` | Read one account | `200` | `404` |
| `PUT` | `/accounts/<id>` | Replace an account | `200` | `400`, `404` |
| `DELETE` | `/accounts/<id>` | Delete an account (idempotent) | `204` | |

### Account model

| Field | Type | Required in request |
|-------|------|---------------------|
| `id` | integer | Assigned by the database |
| `name` | string (64) | Yes |
| `email` | string (64) | Yes |
| `address` | string (256) | Yes |
| `phone_number` | string (32) | No |
| `date_joined` | ISO 8601 date | No, defaults to today |

### Example

```bash
curl -i -X POST http://localhost:8080/accounts \
  -H "X-Forwarded-Proto: https" \
  -H "Content-Type: application/json" \
  -d '{"name": "Jane Doe", "email": "jane@example.com", "address": "1 Main St"}'
```

The `X-Forwarded-Proto` header stands in for a TLS-terminating proxy when testing locally. Without it, the service redirects to HTTPS.

## Run locally with Docker

```bash
git clone https://github.com/HafizSyedAhmedAli/devops-capstone-project.git
cd devops-capstone-project

docker network create accounts-net
docker run -d --name postgresql --network accounts-net \
  -e POSTGRES_PASSWORD=postgres postgres:16-alpine

docker build -t accounts:1.0 .
docker run --rm --name accounts --network accounts-net -p 8080:8080 \
  -e DATABASE_HOST=postgresql accounts:1.0
```

Then, from another terminal:

```bash
curl -H "X-Forwarded-Proto: https" http://localhost:8080/health
```

### Configuration

| Variable | Default |
|----------|---------|
| `DATABASE_URI` | Built from the four variables below |
| `DATABASE_HOST` | `localhost` |
| `DATABASE_NAME` | `postgres` |
| `DATABASE_USER` | `postgres` |
| `DATABASE_PASSWORD` | `postgres` |
| `SECRET_KEY` | Development placeholder; override outside local use |

## Testing

With Python 3.9 and PostgreSQL available on `localhost:5432`:

```bash
python3.9 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
export DATABASE_URI=postgresql://postgres:postgres@localhost:5432/postgres
nosetests
```

To use the database container from the section above, start it with `-p 5432:5432`.

`setup.cfg` enables spec-style output and coverage for the `service` package. The suite covers success and failure paths (`400`, `404`, `405`, `415`), model serialization, the `flask db-create` command and the security headers.

## Security

Flask-Talisman redirects HTTP to HTTPS and adds these headers to HTTPS responses:

| Header | Value |
|--------|-------|
| `Content-Security-Policy` | `default-src 'self'; object-src 'none'` |
| `Strict-Transport-Security` | `max-age=31556926; includeSubDomains` |
| `X-Frame-Options` | `SAMEORIGIN` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |

The API does not implement authentication.

## CI/CD

### Continuous integration (GitHub Actions)

[`ci-build.yaml`](.github/workflows/ci-build.yaml) runs on every push and pull request to `main`. It starts a PostgreSQL service container, lints `service/` with flake8, and runs the test suite with coverage.

### Continuous delivery (Tekton)

The complete pipeline is on the [`cd-pipeline` branch](https://github.com/HafizSyedAhmedAli/devops-capstone-project/tree/cd-pipeline/tekton). The `tekton/` folder on `main` currently holds only the cleanup and clone stages.

```mermaid
flowchart LR
    init[cleanup] --> clone[git-clone]
    clone --> lint[flake8]
    clone --> tests[nosetests]
    lint --> build[buildah]
    tests --> build
    build --> deploy[oc apply]
```

Linting and tests run in parallel, and the image is built only if both pass. Pipeline tests use SQLite, so they need no database server. A [recorded pipeline run](https://github.com/HafizSyedAhmedAli/devops-capstone-project/blob/cd-pipeline/pipelinerun.txt) shows 25 passing tests, 94% coverage and the manifests applied to OpenShift.

## Deploy to OpenShift

The manifests in [`deploy/`](deploy/) define a 3-replica Deployment and a NodePort Service on port 8080. From an authenticated `oc` session:

```bash
# PostgreSQL and its Secret (ephemeral storage, for demos)
oc create -f postgresql-ephemeral-template.json
oc new-app postgresql-ephemeral

# Set the image in deploy/deployment.yaml to one your cluster can pull, then:
oc apply -f deploy/

# Expose the service with TLS terminated at the router
oc create route edge accounts --service=accounts
```

## Acknowledgements

Built as the capstone of the [IBM DevOps and Software Engineering Professional Certificate](https://www.coursera.org/professional-certificates/devops-and-software-engineering), starting from a template by [John Rofrano](https://www.coursera.org/instructor/johnrofrano) that provided the project scaffolding and the initial model and create endpoint.

## License

Licensed under the [Apache License 2.0](LICENSE). Original template © IBM Corporation 2022.
