# Architecture & Pipeline Flow

This document illustrates how the reusable workflows compose together to form a complete CI/CD pipeline.

## End-to-End CI/CD Flow

```mermaid
flowchart LR
    Trigger["Push / PR / Manual Dispatch"] --> Quality

    subgraph Quality["1. Quality Gate"]
        SC["reusable-quality-sonarcloud.yml"]
        SC -->|Node.js| NScan["npm ci + test:cov + SonarCloud"]
        SC -->|Java| JScan["mvn clean verify sonar:sonar"]
    end

    Quality -->|Passed / Skipped| Build

    subgraph Build["2. CI Build & Publish"]
        CI["reusable-ci-build-artifact.yml"]
        CI -->|Node.js| NBuild["npm run build + prune + tar.gz"]
        CI -->|Java| JBuild["mvn clean package (.jar)"]
        NBuild --> Upload["Upload GitHub Artifact"]
        JBuild --> Upload
    end

    Build -->|Push to main or Manual Deploy| Deploy

    subgraph Deploy["3. CD VPS PM2 Deploy"]
        CD["reusable-cd-vps-pm2.yml"]
        CD --> Download["Download Artifact"]
        Download --> SCP["Transfer via SCP to /tmp"]
        SCP --> SSH["SSH: Backup + Extract + PM2 Restart"]
    end
```

## VPS Deployment & Backup Sequence

```mermaid
sequenceDiagram
    participant GH as GitHub Actions Runner
    participant VPS as Target VPS (/var/www)
    participant PM2 as PM2 Process Manager

    GH->>GH: Download artifact from CI job
    GH->>VPS: SCP artifact to /tmp
    GH->>VPS: SSH execute deployment script
    VPS->>VPS: Create /var/www/backups/<app>_<timestamp>
    alt Node.js
        VPS->>VPS: Backup existing app_dir to backups/
        VPS->>VPS: Extract tar.gz & rsync dist/ + node_modules/
        VPS->>PM2: pm2 restart <app_name> || pm2 start <entrypoint>
    else Java (Spring Boot)
        VPS->>VPS: Move existing app.jar to backups/*.jar
        VPS->>VPS: Move new *.jar to app_dir/app.jar
        VPS->>PM2: pm2 restart <app_name> || pm2 start "java ... -jar app.jar"
    end
    VPS-->>GH: Deployment completed successfully
```
