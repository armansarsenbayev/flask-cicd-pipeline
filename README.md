# flask-cicd-pipeline

A small Flask service shipped through a GitHub Actions pipeline: lint, tests on two Python
versions, a secret scan of the whole history, a container image scanned by Trivy before it
is pushed to GHCR, and a manual, approval-gated deploy with rollback by tag.

## Pipeline

```
push / PR ──► lint (ruff) ─┐
              test (3.11, 3.12) ─┼──► image: build ─► Trivy gate ─► push to ghcr.io
              gitleaks (full history) ─┘          (push events only)

workflow_dispatch(tag) ──► deploy (self-hosted runner, "production" environment, needs approval)
```

| Workflow | What it does |
| --- | --- |
| [`ci.yml`](.github/workflows/ci.yml) | `ruff check` and `ruff format --check`; `pytest` on Python 3.11 and 3.12 with JUnit reports uploaded as artifacts; `gitleaks` over the full git history; builds the image, fails on unfixed HIGH/CRITICAL CVEs, then pushes it tagged by commit SHA, semver and branch |
| [`deploy.yml`](.github/workflows/deploy.yml) | Manual run with an image tag as input. Runs on a self-hosted runner behind the `production` environment, so a reviewer must approve it. Deploying an older tag is the rollback |

Other details: least-privilege `permissions` per job, `concurrency` groups (CI runs cancel
older ones, deploys never cancel), and Docker layer caching through the GitHub Actions cache.

## Image

[`Dockerfile`](Dockerfile): `python:3.12-slim` with OS packages upgraded, runs as a non-root
user, exposes port 8000, has a `HEALTHCHECK` on `/healthz`, and gets the version through the
`APP_VERSION` build argument.

## Endpoints

| Method | Path | Response |
| --- | --- | --- |
| GET | `/` | Hostname and a greeting |
| GET | `/healthz` | `{"status": "ok"}` |
| GET | `/version` | `{"version": "<APP_VERSION>"}` (`dev` by default) |

## Run locally

```bash
pip install -r requirements-dev.txt
pytest -q
ruff check . && ruff format --check .
python app.py                      # http://localhost:8000

# or in a container
docker build --build-arg APP_VERSION=local -t flask-cicd-pipeline .
docker run --rm -p 8000:8000 flask-cicd-pipeline
curl localhost:8000/version
```

## Stack

Python 3.12, Flask, pytest, ruff, Docker, GitHub Actions, GHCR, Trivy, gitleaks.
