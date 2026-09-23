# SIPS.Connect.Portal (Docker Deployment Guide)

[![Docker Pulls](https://img.shields.io/docker/pulls/abdoulhakim/sips-connect-portal)](https://hub.docker.com/r/abdoulhakim/sips-connect-portal)
[![Docker Image Size](https://img.shields.io/docker/image-size/abdoulhakim/sips-connect-portal/latest)](https://hub.docker.com/r/abdoulhakim/sips-connect-portal)
[![Docker Tag](https://img.shields.io/docker/v/abdoulhakim/sips-connect-portal/latest)](https://hub.docker.com/r/abdoulhakim/sips-connect-portal/tags)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![HTTPS](https://img.shields.io/badge/HTTPS-enabled-green)](#)

A **Dockerized Next.js management portal** for the **Somali Instant Payment System (SIPS) Connect** platform, running with secure HTTPS by default and **UI-driven runtime configuration**.

- **Zero `.env` files** required for runtime setup.
- **No container rebuilds** needed for configuration changes.
- **UI-managed setup**: Start the container and configure API endpoints and Keycloak directly from the browser interface.

---

## Ownership, Authorship & Licensing

This repository is owned by **SOMALI PAYMENT SWITCH (SPS) LTD**.

### Technical Leadership & Developers

- **Abdihakim Mohamed** ([@Abdoul-Hakim101](https://github.com/Abdoul-Hakim101)): Lead UI Portal Developer and Docker Container Maintainer (`abdoulhakim/sips-connect-portal`).
- **Abdulshakur Ahmed Aided** ([@hanadderia](https://github.com/hanadderia)): SIPS System Architect and Technical Lead.
- **Abdi-nasir** ([@Abdi-nasir](https://github.com/Abdi-nasir)): UI Portal Developer and Contributor.

This repository is released under the **Apache License 2.0**.

---

## 🔖 Branching & Releases

- `main` → Always points to the latest stable release (`abdoulhakim/sips-connect-portal:latest`).
- `release/x.y.z` → Frozen release branches for legacy versions.

---

## ✨ Key Features

* 🔐 **HTTPS Enabled**: Custom HTTPS server with SSL/TLS certificate mounting.
* 🧠 **UI-Driven Config**: Runtime configuration via JSON (`ui-config/settings.json`), editable directly from `/setup-config`.
* 🚫 **No Hardcoded Secrets**: Complete separation of code, secrets, and deployment configuration.
* 🔑 **Keycloak Authentication**: Integrated Keycloak OIDC authentication support.
* 🐳 **Docker Hub Ready**: Production-optimized container image (`abdoulhakim/sips-connect-portal`).
* 🛡️ **Profile Guards**: Profile-based feature visibility (`uat`, `sit`, `prod`) to enforce production security.

---

## 📁 Project Structure

```
SIPS.Connect.Portal/
├── tls-certs/                # TLS certificates (user-provided)
│   ├── tls.crt               # User TLS certificate
│   └── tls.key               # User TLS private key
├── ui-config/                # Persistent runtime configuration
│   └── settings.json         # Runtime configuration file
├── ui-runtime-config/        # Persisted payment and verification form settings
├── screenshots/               # Setup documentation screenshots
│   ├── 190617.png             # Configuration correction screen
│   └── 190618.png             # Initial setup screen
├── docker-compose.yml        # Docker Compose deployment file
├── Dockerfile                # Portal container build file
├── entrypoint-https.sh       # Container startup script
├── .gitignore
├── .dockerignore
└── README.md
```

> ✅ Ships with default `ui-config/settings.json`.
> ❗ Required setup includes TLS certificates in `tls-certs/`; the UI configuration and `ui-runtime-config` directory are mounted into the container.

---

## 🔐 TLS Certificates Setup (Required)

### Local Development (Self-Signed Certificates)

```bash
mkdir -p tls-certs
cd tls-certs

openssl genrsa -out tls.key 2048
openssl req -new -x509 -key tls.key -out tls.crt -days 365 -subj "/CN=127.0.0.1"
```

Resulting folder structure:

```
tls-certs/
├── tls.crt
└── tls.key
```

---

## ⚙️ Runtime Configuration (`ui-config/settings.json`)

The application ships with a default configuration schema:

```json
{
  "config": {
    "api": {
      "baseUrl": ""
    },
    "keycloak": {
      "url": "",
      "realm": "",
      "clientId": ""
    },
    "profile": "uat",
    "uiGuards": {
      "forceFormCompletion": true,
      "setupConfirmed": false
    }
  }
}
```

### What This Controls

- **API Base URL**: Backend SIPS Connect gateway endpoints.
- **Keycloak Auth**: Realm, client ID, and Keycloak server URL.
- **Active Profile**: `uat`, `sit`, or `prod` (controls feature visibility).
- **UI Behavior Guards**: Force setup form completion prior to accessing dashboard views.

All values can be updated directly from the UI after startup.

---

## 🐳 Running the Application

### Option 1: Using Docker Hub Image Directly

```bash
docker pull abdoulhakim/sips-connect-portal:latest
```

### Option 2: Using Docker Compose

1. Ensure `tls-certs/tls.crt` and `tls-certs/tls.key` exist.
2. Ensure `ui-runtime-config` exists and is writable by the container.
3. Run the container:

```bash
docker-compose up -d
```

4. Open your browser at:

```
https://localhost:3000
```

*(Accept the browser self-signed certificate notice if testing locally).*

---

## 🖼️ First-Time Setup (UI Flow)

1. Portal starts and loads default configuration from `ui-config/settings.json`.
2. Setup screen is automatically displayed at `/setup-config`.
3. User inputs API and Keycloak connection details.
4. Settings are saved to disk (`settings.json`).
5. Dashboard features unlock according to the selected environment profile.

### Initial Setup View
![Initial Setup](screenshots/190618.png)

### Configuration Correction View

If the API or Keycloak values entered during initial setup are incorrect, open `/setup-config` again and update them.

![Configuration correction](screenshots/190617.png)

---

## 🛠️ Troubleshooting

### Reopen setup

Open `/setup-config` to correct the API base URL, Keycloak URL, realm, client ID, or active profile. Changes are saved to `ui-config/settings.json`.

### Configuration files

The container requires `ui-config/settings.json` mounted as `/app/app-config.json` and a writable `ui-runtime-config/` directory mounted as `/app/runtime-config`.

### TLS certificates

The container requires `tls-certs/tls.crt` and `tls-certs/tls.key`. It will stop if either file is missing.

### Profiles and certificates

Use `uat`, `sit`, or `prod` as the active profile. `SIPS_BACKEND_ALLOW_SELF_SIGNED=true` is intended only for UAT/SIT and must be disabled for PROD.

### View logs

```powershell
docker compose logs -f portal
```

---

## 📌 Maintenance & Governance

- **Repository Owner**: SOMALI PAYMENT SWITCH (SPS) LTD
- **Docker Hub Container**: [`abdoulhakim/sips-connect-portal`](https://hub.docker.com/r/abdoulhakim/sips-connect-portal)
- **License**: Apache License 2.0
