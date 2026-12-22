# Reusable Workflows

Centralized, enterprise-grade GitHub Actions reusable workflows for personal projects (Java Spring microservices/monoliths, monorepos, and Node.js applications).

## Workflows

| Workflow | Purpose | File |
| :--- | :--- | :--- |
| **Quality - SonarCloud** | Runs SonarCloud static analysis & Quality Gate (Java/Maven & Node.js) | [`reusable-quality-sonarcloud.yml`](.github/workflows/reusable-quality-sonarcloud.yml) |
| **CI - Build & Publish Artifact** | Builds application and uploads deployment artifact | [`reusable-ci-build-artifact.yml`](.github/workflows/reusable-ci-build-artifact.yml) |
| **CD - VPS PM2 Deploy** | Downloads artifact and deploys to a VPS via SCP/SSH + PM2 | [`reusable-cd-vps-pm2.yml`](.github/workflows/reusable-cd-vps-pm2.yml) |

### Example Caller Pipelines
- [`example-ci-cd-java.yml`](.github/workflows/example-ci-cd-java.yml) — Java Spring (Maven) CI/CD pipeline
- [`example-ci-cd-nodejs.yml`](.github/workflows/example-ci-cd-nodejs.yml) — Node.js CI/CD pipeline

---

## How to Use in New or Existing Projects

### 1. Configure GitHub Secrets in the Target Repository
In your project's **Settings → Secrets and variables → Actions**, add the secrets required by the workflows you call:
- **For SonarCloud (`reusable-quality-sonarcloud.yml`):**
  - `SONAR_TOKEN`: Your SonarCloud token for that organization/account.
- **For VPS Deploy (`reusable-cd-vps-pm2.yml`):**
  - `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`, and optionally `VPS_PORT` (defaults to `22`).

### 2. Create `.github/workflows/ci-cd.yml` in Your Project
Reference any workflow using `pedroo-nietoo/reusable-workflows/.github/workflows/<workflow>.yml@main` (or pin to a release tag/commit SHA).

#### Scenario A: Java Spring Monolith (Single Repo, Custom SonarCloud Org)
```yaml
name: CI/CD - Spring Monolith

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  sonar:
    uses: pedroo-nietoo/reusable-workflows/.github/workflows/reusable-quality-sonarcloud.yml@main
    with:
      language: "java"
      java_version: "21"
      sonar_organization: "my-other-org"
      sonar_project_key: "my-other-org_monolith-api"
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}

  build:
    needs: sonar
    uses: pedroo-nietoo/reusable-workflows/.github/workflows/reusable-ci-build-artifact.yml@main
    with:
      language: "java"
      java_version: "21"
      artifact_name: "monolith-jar"

  deploy:
    needs: build
    if: github.event_name == 'push'
    uses: pedroo-nietoo/reusable-workflows/.github/workflows/reusable-cd-vps-pm2.yml@main
    with:
      language: "java"
      artifact_name: "monolith-jar"
      source_path: "artifact/*.jar"
      scp_strip_components: 1
      app_dir: "/var/www/monolith-api"
      app_name: "monolith-api"
      java_opts: "-Xms512m -Xmx1024m"
      spring_profiles_active: "prod"
    secrets: inherit
```

#### Scenario B: Java Spring Microservice in a Monorepo
```yaml
jobs:
  sonar_orders:
    uses: pedroo-nietoo/reusable-workflows/.github/workflows/reusable-quality-sonarcloud.yml@main
    with:
      language: "java"
      java_version: "17"
      working_directory: "services/orders-api"
      sonar_organization: "pedroo-nietoo"
      sonar_project_key: "pedroo-nietoo_orders-api"
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```
