# Reusable Workflows

Centralized, enterprise-grade GitHub Actions reusable workflows for personal projects (Java/Spring Boot microservices/monoliths with Docker & GHCR, monorepos, and Node.js applications).

## Workflows

| Workflow | Purpose | File |
| :--- | :--- | :--- |
| **CI - Java Verify & Security** | Runs `./mvnw verify`, JaCoCo upload, Trivy FS/Image scans, CycloneDX SBOM, and Docker build validation | [`reusable-ci-java-verify.yml`](.github/workflows/reusable-ci-java-verify.yml) |
| **Quality - SonarCloud / SonarQube** | Runs SonarCloud/SonarQube static analysis & Quality Gate (supports reusing JaCoCo artifact) | [`reusable-quality-sonarcloud.yml`](.github/workflows/reusable-quality-sonarcloud.yml) |
| **CI - Build & Publish Artifact** | Builds application (`./mvnw` or `npm`) and uploads deployment artifact | [`reusable-ci-build-artifact.yml`](.github/workflows/reusable-ci-build-artifact.yml) |
| **CD - Docker GHCR** | Builds and pushes multi-tag Docker image to GHCR with SLSA provenance & SBOM | [`reusable-cd-docker-ghcr.yml`](.github/workflows/reusable-cd-docker-ghcr.yml) |
| **CD - VPS PM2 Deploy** | Downloads artifact and deploys to a VPS via SCP/SSH + PM2 | [`reusable-cd-vps-pm2.yml`](.github/workflows/reusable-cd-vps-pm2.yml) |

### Example Caller Pipelines
- [`examples/ci-cd-java.yml`](examples/ci-cd-java.yml) — Java Spring (Maven) + VPS PM2 pipeline
- [`examples/ci-cd-nodejs.yml`](examples/ci-cd-nodejs.yml) — Node.js + VPS PM2 pipeline

---

## How to Use in New or Existing Projects

### Scenario 1: Java 21 / Spring Boot + Docker + GHCR (`verify` → `sonar` → `publish-ghcr`)

In your project's `.github/workflows/ci-cd.yml`:

```yaml
name: CI/CD - Spring Boot + GHCR

on:
  push:
    branches: [main]
    tags: ["v*"]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  verify:
    uses: Pedroo-Nietoo/reusable-workflows/.github/workflows/reusable-ci-java-verify.yml@main
    with:
      java_version: "21"
      maven_command: "verify -B"
      jacoco_artifact_name: "jacoco-report"
      image_name: "my-spring-service"

  sonar:
    needs: verify
    uses: Pedroo-Nietoo/reusable-workflows/.github/workflows/reusable-quality-sonarcloud.yml@main
    with:
      language: "java"
      java_version: "21"
      sonar_organization: "pedroo-nietoo"
      sonar_host_url: "https://sonarcloud.io"
      jacoco_artifact_name: "jacoco-report"
      quality_gate_wait: true
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}

  publish_ghcr:
    needs: [verify, sonar]
    permissions:
      contents: read
      packages: write
      id-token: write
      attestations: write
    if: github.event_name == 'push'
    uses: Pedroo-Nietoo/reusable-workflows/.github/workflows/reusable-cd-docker-ghcr.yml@main
    with:
      provenance: true
      sbom: true
      publish_latest_on_main: true
```

### Scenario 2: Java Spring Microservice in a Monorepo

```yaml
jobs:
  verify_orders:
    uses: Pedroo-Nietoo/reusable-workflows/.github/workflows/reusable-ci-java-verify.yml@main
    with:
      java_version: "21"
      working_directory: "services/orders-api"
      jacoco_artifact_name: "jacoco-orders"
      image_name: "orders-api"

  sonar_orders:
    needs: verify_orders
    uses: Pedroo-Nietoo/reusable-workflows/.github/workflows/reusable-quality-sonarcloud.yml@main
    with:
      language: "java"
      java_version: "21"
      working_directory: "services/orders-api"
      sonar_organization: "my-other-org"
      sonar_project_key: "my-other-org_orders-api"
      jacoco_artifact_name: "jacoco-orders"
    secrets:
      SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```
