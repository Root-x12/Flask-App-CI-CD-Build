# Flask DevSecOps Lab

[![CI Pipeline](https://github.com/root-devsecops/my-project/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/root-devsecops/my-project/actions/workflows/ci.yml)

A hands-on DevSecOps project built around a small Flask API. The lab shows how to build a non-root container, inspect security findings in GitHub Actions, and compare Kubernetes and Terraform configurations with different security controls.

The Flask API includes demonstration routes. Login, logout, and profile return sample responses, and `/crash` intentionally triggers a server error. Run the lab locally or in an isolated training environment.

## Run locally

Requires Python 3.12.

```bash
git clone https://github.com/root-devsecops/my-project.git
cd my-project
python -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python -m flask --app app run --host 127.0.0.1 --port 5000
```

On Windows PowerShell, activate the environment with `.\.venv\Scripts\Activate.ps1`.

```bash
curl --fail --silent --show-error http://127.0.0.1:5000/health
curl --fail --silent --show-error http://127.0.0.1:5000/version
```

| Endpoint | Purpose |
| --- | --- |
| `GET /` | Service description |
| `GET /health` | Basic HTTP health check |
| `GET /version` | API version |

## Run in Docker

Requires Docker Engine or Docker Desktop. The multi-stage build runs Gunicorn as a non-root user. This command binds the app to loopback, drops Linux capabilities, and mounts a writable temporary directory for the read-only container.

```bash
docker build -f dockerfile -t flask-app:local .
docker run --rm --name flask-devsecops \
  -p 127.0.0.1:5000:5000 \
  --read-only --tmpfs /tmp \
  --cap-drop ALL --security-opt no-new-privileges:true \
  flask-app:local
```

To start Flask with a local Vault instance, use Docker Compose v2. The Compose file uses Vault development mode and a public example token intended for this local lab. Vault starts with an empty, in-memory store.

```bash
docker compose -f Docker-compose.yml up --build -d
docker compose -f Docker-compose.yml exec \
  -e VAULT_ADDR=http://127.0.0.1:8200 \
  -e VAULT_TOKEN=dev-root-token vault \
  vault kv put -mount=secret flask-app secret_key=local-lab-value
docker compose -f Docker-compose.yml restart flask
curl --fail --silent --show-error http://127.0.0.1:5000/health
```

Flask reads `secret/flask-app` at startup when `VAULT_TOKEN` is set. Set `VAULT_ADDR` for the Vault endpoint and `SECRET_KEY` for the environment fallback. Bring down the stack with `docker compose -f Docker-compose.yml down`.

## CI and security scanning

The [CI workflow](.github/workflows/ci.yml) runs on pushes and pull requests targeting `master`. It checks the API before running the security jobs. Open an [Actions run](https://github.com/root-devsecops/my-project/actions/workflows/ci.yml) to see the job logs and download available reports.

| Check | Tool | How to read the result |
| --- | --- | --- |
| HTTP smoke test | Flask test client | Fails if the API response or expected security headers change |
| Python static analysis | Bandit and Semgrep | Bandit gates high-severity findings at medium confidence or above. Semgrep reports error-level findings |
| Container and repository configuration | Trivy | Publishes separate JSON reports for image vulnerabilities and configuration findings |
| Software composition analysis | Grype | Fails on high or critical findings detected by the dependency scan |
| Software bill of materials | Syft and Grype | Exports a CycloneDX SBOM and scans it for critical vulnerabilities |
| Baseline web scan | OWASP ZAP | Reports findings from the Flask service on the CI runner |
| Infrastructure checks | Checkov, Trivy, and Kubesec | Reports Terraform, workflow, and Kubernetes findings as advisory checks |

The advisory jobs are designed for triage. A green workflow can still contain findings. The Kubernetes job sends `k8s/base/pod-secure.yaml` to the public Kubesec service.

## Repository guide

| Path | Contents |
| --- | --- |
| [app.py](app.py) | Flask API and Vault configuration |
| [dockerfile](dockerfile) and [Docker-compose.yml](Docker-compose.yml) | Multi-stage image and local Flask/Vault stack |
| [.github/workflows/ci.yml](.github/workflows/ci.yml) | Smoke test, scanners, and artifact uploads |
| [.semgrep/custom-rules.yml](.semgrep/custom-rules.yml) | Additional rules for local Semgrep exercises |
| [k8s/](k8s/) | Pod security, RBAC, network policy, health probes, and resource limits |
| [terraform/](terraform/) | Insecure and hardened AWS examples for static review |
| [threat-model.json](threat-model.json) | Threat model source |
| [code_review_fixed.py](code_review_fixed.py) | Separate Python code-review exercise |

The Kubernetes directory includes an intentionally insecure pod and example Secret values. Review the image references and provision your own secrets before selecting manifests for a cluster. The Terraform files declare alternative versions of the same resources and share a directory for comparison. Inspect them with a static scanner. Applying the examples requires a separate configuration, real infrastructure inputs, and an AWS account.

## Contributing

Use a feature branch and open a pull request against `master`. Include the verification you ran and explain any scanner findings your change intentionally introduces. Keep real keys, credentials, and generated reports out of commits.
