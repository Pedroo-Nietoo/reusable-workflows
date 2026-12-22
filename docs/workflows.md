# Workflows Reference

Complete specification of inputs, secrets, and outputs for all reusable workflows in `.github/workflows/`.

---

## Reusable Quality - SonarCloud

**File:** [`reusable-quality-sonarcloud.yml`](../.github/workflows/reusable-quality-sonarcloud.yml)

Runs SonarCloud static analysis and enforces the Quality Gate for `nodejs` or `java` projects.

### Inputs

| Input | Type | Required | Default | Description |
| :--- | :--- | :---: | :--- | :--- |
| `language` | `string` | Yes | — | Project language (`'nodejs'` or `'java'`) |
| `working_directory` | `string` | No | `"."` | Working directory for monorepos/microservices |
| `node_version` | `string` | No | `"22"` | Node.js version |
| `java_version` | `string` | No | `"17"` | Java version (Temurin) |
| `sonar_organization` | `string` | No | `"pedroo-nietoo"` | SonarCloud organization key |
| `sonar_project_key` | `string` | No | `""` | SonarCloud project key (defaults to `owner_repo`) |
| `sonar_args` | `string` | No | `""` | Additional `-Dsonar.*` arguments |
| `maven_args` | `string` | No | `""` | Additional Maven arguments (e.g. `'-pl service-a -am'`) |

### Secrets

| Secret | Required | Description |
| :--- | :---: | :--- |
| `SONAR_TOKEN` | Yes | SonarCloud authentication token |

---

## Reusable CI - Build & Publish Artifact

**File:** [`reusable-ci-build-artifact.yml`](../.github/workflows/reusable-ci-build-artifact.yml)

Builds the application and uploads a deployment artifact (`deployment-package.tar.gz` for Node.js, `target/*.jar` for Java).

### Inputs

| Input | Type | Required | Default | Description |
| :--- | :--- | :---: | :--- | :--- |
| `language` | `string` | Yes | — | Project language (`'nodejs'` or `'java'`) |
| `artifact_name` | `string` | Yes | — | Name of the uploaded artifact |
| `working_directory` | `string` | No | `"."` | Working directory for monorepos/microservices |
| `node_version` | `string` | No | `"22"` | Node.js version |
| `java_version` | `string` | No | `"17"` | Java version (Temurin) |
| `artifact_path` | `string` | No | `""` | Custom artifact path |
| `maven_args` | `string` | No | `""` | Additional Maven arguments (e.g. `'-pl service-a -am'`) |
| `skip_tests` | `boolean` | No | `true` | Skip tests during Maven package |
| `retention_days` | `number` | No | `1` | Artifact retention in days |

### Outputs

| Output | Description |
| :--- | :--- |
| `artifact_name` | Name of the published artifact |

---

## Reusable CD - VPS PM2 Deploy

**File:** [`reusable-cd-vps-pm2.yml`](../.github/workflows/reusable-cd-vps-pm2.yml)

Downloads the CI artifact, transfers it to the target VPS via SCP, backs up the previous release, and restarts the process with PM2.

### Inputs

| Input | Type | Required | Default | Description |
| :--- | :--- | :---: | :--- | :--- |
| `language` | `string` | Yes | — | Runtime environment (`'nodejs'` or `'java'`) |
| `artifact_name` | `string` | Yes | — | Artifact name to download |
| `source_path` | `string` | Yes | — | Local artifact path to transfer via SCP |
| `app_dir` | `string` | Yes | — | Target directory on the VPS |
| `app_name` | `string` | Yes | — | PM2 process name |
| `scp_strip_components` | `number` | No | `0` | Number of leading path components to strip in SCP |
| `environment` | `string` | No | `"production"` | GitHub Deployment Environment name |
| `node_version` | `string` | No | `"22.0.0"` | NVM Node.js version on the VPS |
| `entrypoint` | `string` | No | `"dist/main.js"` | Node.js entrypoint relative to `app_dir` |
| `java_opts` | `string` | No | `""` | JVM options (e.g. `'-Xms256m -Xmx512m'`) |
| `spring_profiles_active` | `string` | No | `""` | Spring Boot active profile (e.g. `'prod'`) |

### Secrets

| Secret | Required | Description |
| :--- | :---: | :--- |
| `VPS_HOST` | Yes | Target VPS hostname or IP address |
| `VPS_USER` | Yes | SSH username |
| `VPS_SSH_KEY` | Yes | Private SSH key for authentication |
| `VPS_PORT` | No | SSH port (defaults to `22`) |
