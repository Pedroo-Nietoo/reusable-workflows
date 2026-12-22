# VPS & Secrets Setup

Operational guide for preparing a target VPS and configuring GitHub repository/environment secrets for [`reusable-cd-vps-pm2.yml`](../.github/workflows/reusable-cd-vps-pm2.yml) and [`reusable-quality-sonarcloud.yml`](../.github/workflows/reusable-quality-sonarcloud.yml).

## 1. GitHub Secrets Configuration

Configure the following secrets in your caller repository (under **Settings > Secrets and variables > Actions** or within the target **Environment**, e.g. `production`):

| Secret | Used By | Description |
| :--- | :--- | :--- |
| `SONAR_TOKEN` | Quality | SonarCloud token with analysis permissions |
| `VPS_HOST` | CD | Public IP or domain of the VPS |
| `VPS_USER` | CD | SSH user with write access to `app_dir` and `/var/www/backups` |
| `VPS_SSH_KEY` | CD | Private SSH key (PEM/OpenSSH format) |
| `VPS_PORT` | CD | Optional custom SSH port (defaults to `22`) |

## 2. Target VPS Prerequisites

### Directory Permissions

Ensure the SSH user owns or has write permissions to:
- Target application directory (`app_dir`, e.g. `/var/www/spring-api`)
- Backup directory (`/var/www/backups`)

### PM2 Process Manager

PM2 must be installed globally and available in the SSH user's `PATH`:

```bash
npm install -g pm2
```

### Node.js Applications

The CD workflow loads Node.js via **NVM** using `inputs.node_version` (default `22.0.0`):

```bash
# Install NVM and the target Node.js version
nvm install 22.0.0
```

### Java (Spring Boot) Applications

Ensure a compatible JRE/JDK (`java` binary) is installed and available in the default `PATH` on the VPS.

## 3. Backups & Rollback

Every deployment automatically archives the previous release before updating:
- **Node.js**: Copies `app_dir` to `/var/www/backups/<app_name>_<YYYYMMDD_HHMMSS>`
- **Java**: Moves `app_dir/app.jar` to `/var/www/backups/<app_name>_<YYYYMMDD_HHMMSS>.jar`

To roll back manually, restore the desired backup from `/var/www/backups/` and run `pm2 restart <app_name>`.
