# iOS Fastlane + GitHub Actions

Automated iOS build & deployment pipeline using **Fastlane** and **GitHub Actions**.  
One button click → Build → Upload to TestFlight or submit to App Store. No manual Xcode steps.

---

## How It Works

```
Click "Run Workflow" on GitHub
           ↓
Self-hosted runner (your Mac) picks up the job
           ↓
get_provisioning_profile → Downloads fresh profile from Apple
           ↓
update_code_signing_settings → Switches to manual signing
           ↓
gym → Builds, archives and exports the IPA
           ↓
upload_to_testflight / upload_to_app_store → Ships it
```

---

## Quick Start

> **Upload to TestFlight?**
> ```bash
> fastlane upload
> ```

> **Submit to App Store?**
> ```bash
> fastlane release
> ```

> **Trigger from GitHub (no terminal needed)?**
> Go to **Actions → iOS Deploy → Run workflow** → choose `upload` or `release`

---

## Setup Guide

### 1. Install Fastlane
```bash
brew install fastlane
```

### 2. Configure environment variables
Copy `.env.example` to `.env` and fill in your values:
```bash
cp .env.example .env
```

| Variable | Description |
|----------|-------------|
| `APP_STORE_KEY_ID` | App Store Connect API Key ID |
| `APP_STORE_ISSUER_ID` | App Store Connect Issuer ID |
| `APP_STORE_KEY_PATH` | Path to `.p8` file (local use) |
| `APP_STORE_KEY_CONTENT` | Base64 encoded `.p8` (for CI) |
| `APP_IDENTIFIER` | App bundle identifier |
| `APPLE_ID` | Your Apple ID email |
| `TEAM_ID` | Apple Developer Team ID |
| `PROJECT_NAME` | Xcode project name |
| `SCHEME_NAME` | Xcode scheme name |

### 3. Set up GitHub Secrets
Add all variables from `.env.example` to:  
`GitHub Repo → Settings → Secrets and variables → Actions`

To get `APP_STORE_KEY_CONTENT` (base64 of your .p8):
```bash
base64 -i /path/to/AuthKey.p8 | pbcopy
```

### 4. Set up Self-Hosted Runner
Go to: `Repo → Settings → Actions → Runners → New self-hosted runner`  
Follow the macOS setup steps, then run:
```bash
cd ~/actions-runner && ./run.sh
```

Your Mac is now the CI server — no certificate export needed!

### 5. Run
```bash
fastlane upload    # TestFlight
fastlane release   # App Store
```

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| **Fastlane gym** | Build & archive |
| **Fastlane sigh** | Download provisioning profile |
| **Fastlane pilot** | TestFlight upload |
| **Fastlane deliver** | App Store submission |
| **GitHub Actions** | CI/CD trigger |
| **Self-hosted runner** | Your Mac as build server |
| **App Store Connect API (p8)** | Secure, password-free auth |

---

## Project Structure

```
.github/
└── workflows/
    └── deploy.yml       # GitHub Actions workflow
fastlane/
├── Appfile              # App identity config
└── Fastfile             # upload + release lanes
.env.example             # Environment variables template
.gitignore               # Keeps secrets out of git
```

---

## Author
**Bilal Zafar** — iOS Developer
