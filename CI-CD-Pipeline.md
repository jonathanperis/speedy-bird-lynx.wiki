# CI/CD Pipeline

All automation runs on GitHub Actions. Workflows are in `.github/workflows/`.

## Workflow Overview

| Workflow | File | Trigger | What it does |
|----------|------|---------|-------------|
| **CI** | `ci.yml` | Push/PR to `main` | Install, type-check, build Lynx bundles |
| **Deploy Web** | `deploy-web.yml` | Push to `main` | Deploy `docs/` to GitHub Pages |
| **Build Android** | `build-android.yml` | Push to `main`, tags, manual | Build signed APK, create GitHub Release |
| **Build iOS** | `build-ios.yml` | Tags, manual | Build iOS archive (unsigned) |
| **Release** | `release.yml` | Version tags (`v*`) | Collect artifacts, create full GitHub Release |

## CI Workflow

Runs on every push and pull request. Validates the codebase compiles and builds:

1. `npm ci` — Install dependencies
2. `npx tsc --noEmit` — TypeScript type-checking
3. `npm run build` — Build Lynx and web bundles
4. Upload bundles as artifact (14-day retention)

## Deploy Web

Deploys the `docs/` directory (standalone canvas game) to GitHub Pages on every push to `main`. Uses `actions/deploy-pages`.

## Build Android

The main production workflow. On every push to `main`:

1. **Version computation** — From git tag (`v1.2.3` -> `1.2.3`) or short SHA (`0.0.0-a1b2c3d`)
2. **Build Lynx bundle** — `npm run build`
3. **Copy bundle** — Into `android/app/src/main/assets/`
4. **Decode keystore** — From `KEYSTORE_BASE64` secret
5. **Gradle build** — `./gradlew assembleRelease` with signing env vars
6. **Git tag** — Creates `build/<version>` tag on `main` pushes
7. **GitHub Release** — Creates a release (pre-release for `main`, full for `v*` tags) with APK attached

### Android Signing Secrets

| Secret | Purpose |
|--------|---------|
| `KEYSTORE_BASE64` | Base64-encoded release keystore |
| `KEYSTORE_PASSWORD` | Keystore password |
| `KEY_ALIAS` | Key alias name |
| `KEY_PASSWORD` | Key password |

### Versioning

| Trigger | Version Name | Version Code | Release Type |
|---------|-------------|-------------|-------------|
| Push to `main` | `0.0.0-<sha>` | Epoch-based | Pre-release |
| Tag `v1.2.3` | `1.2.3` | Epoch-based | Full release |

## Build iOS

Scaffolded but requires manual setup:

1. Create Xcode project (see [Native Host Apps](Native-Host-Apps))
2. Enroll in Apple Developer Program ($99/year)
3. Configure signing secrets

Currently builds an unsigned archive. See the workflow file header for detailed setup instructions.

## Release Workflow

Triggered by version tags (`v*`). Builds Lynx bundles and conditionally builds Android/iOS if their native projects exist. Creates a GitHub Release with all available artifacts and auto-generated release notes.
