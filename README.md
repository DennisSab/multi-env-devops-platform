# Multi-Environment DevOps Platform

[![Deploy](https://github.com/DennisSab/multi-env-devops-platform/actions/workflows/deploy.yml/badge.svg)](https://github.com/DennisSab/multi-env-devops-platform/actions/workflows/deploy.yml)
![Terraform](https://img.shields.io/badge/Terraform-AWS-7B42BC?logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Monitoring-Prometheus%20%2B%20Grafana-E6522C?logo=prometheus&logoColor=white)

A small platform that moves code through **dev → staging → prod** on AWS, the way a real team ships. Terraform creates the server, GitHub Actions builds and deploys a Docker image for each environment, Nginx routes traffic, and Prometheus and Grafana watch the app.

> **Status:** the EC2 server is stopped to avoid cloud costs. The pipeline still builds and pushes the image on every push; the SSH deploy step runs only when the repository variable `DEPLOY_ENABLED` is `true`. `terraform apply` brings the whole environment back.

## What it shows

- **Infrastructure as Code:** Terraform provisions an EC2 instance (Ubuntu 22.04, `eu-central-1`), a security group with SSH limited to known IPs, and an optional Elastic IP. A `user_data` script installs Docker on first boot.
- **Git-based promotion:** each branch is an environment. A PR from `dev` to `staging`, then `staging` to `main`, promotes a change.
- **CI/CD:** on every push to `dev`, `staging` or `main`, GitHub Actions builds the image, tags it with the environment, pushes it to Docker Hub and deploys it over SSH.
- **Three environments on one host:** Docker Compose runs `app-dev`, `app-staging` and `app-prod` side by side, and Nginx routes `/dev/`, `/staging/` and `/` to them.
- **Observability:** the Node.js app exposes `/metrics` with `prom-client` (default process metrics and an `http_requests_total` counter). Prometheus scrapes it every 5 s and Grafana shows the dashboards.

## Architecture

```mermaid
flowchart LR
  dev["Developer"] -- "git push / PR" --> gh["GitHub<br/>dev · staging · main"]
  gh -- triggers --> ga["GitHub Actions<br/>build · tag · push · deploy"]
  ga -- "push image :env" --> hub[("Docker Hub")]
  ga -- "SSH: deploy.sh env" --> ec2

  subgraph ec2["AWS EC2 (Terraform)"]
    nginx["Nginx :80"]
    nginx -- "/" --> prod["app-prod"]
    nginx -- "/staging/" --> stg["app-staging"]
    nginx -- "/dev/" --> devapp["app-dev"]
    prom["Prometheus :9090"] -- "scrape /metrics" --> prod
    graf["Grafana :3003"] --> prom
  end

  hub -- "docker compose pull" --> ec2
  users["Users"] -- HTTP --> nginx
```

## How a change reaches production

| Step | Branch | What happens |
|---|---|---|
| 1 | `dev` | Push. The pipeline builds `multi-env-node-app:dev` and redeploys `app-dev`. |
| 2 | `dev → staging` | Merge the PR. The pipeline builds `:staging` and redeploys `app-staging`. |
| 3 | `staging → main` | Merge the PR. The pipeline builds `:prod` and redeploys `app-prod`. |

`deploy/deploy.sh` validates the environment name and runs `docker compose pull` and `up -d` for only that service, so the other environments keep running.

## Repository layout

```text
app/          Node.js app with Prometheus metrics, and its Dockerfile
deploy/       docker-compose.yml, nginx.conf, prometheus.yml, deploy.sh
terraform/    EC2, security group, Elastic IP, user_data bootstrap
.github/      deploy.yml pipeline
```

## Run it yourself

**1. Provision the server**

```bash
cd terraform
terraform init
terraform apply \
  -var="key_name=<your-ec2-key-pair>" \
  -var='ssh_allowed_cidrs=["<your-ip>/32"]'
terraform output public_ip_to_use
```

**2. Add repository secrets** in *Settings → Secrets and variables → Actions*:
`DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `EC2_HOST`, `EC2_USER`, `EC2_SSH_KEY`, and the variable `DEPLOY_ENABLED=true`.

**3. Push to `dev`** and open `http://<server-ip>/dev/`. Promote with PRs to `staging` and `main`.

**Run locally** (no AWS):

```bash
cd app && npm install && APP_ENV=local node server.js
curl localhost:3000 && curl localhost:3000/metrics
```

## Next steps

- Move the Grafana admin password to a secret and provision dashboards as code.
- Scrape all three environments in Prometheus, not only prod.
- Add a test and lint stage before the build, and a manual approval before prod.
- Use remote Terraform state (S3 + DynamoDB lock) and push images to Amazon ECR.

## Author

**Ntenis Sampani**, MSc Computer Science student, looking for entry-level Cloud, DevOps and SRE roles.
[GitHub](https://github.com/DennisSab) · [LinkedIn](https://www.linkedin.com/in/ntenis-sampani-5b1516293/)
