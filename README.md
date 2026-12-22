# Lisan Pro

Lisan Pro is a web-based mobile application packaged for Android using **Capacitor** and automated builds via **GitHub Actions**.

## Project Structure

- `package.json` — Project scripts and dependencies
- `capacitor.config.json` — Capacitor Android configuration
- `www/` — Web assets (`index.html`, `manifest.json`, `sw.js`)
- `.github/workflows/build-apk.yml` — GitHub Actions workflow for building the APK
- `.gitignore` — Ignored files and build artifacts[span_0](start_span)[span_0](end_span)

## Automated APK Build (GitHub Actions)

1. Push the repository (including `lisan-pro-ready-v3.zip` if building from the archive and `.github/workflows/build-apk.yml`) to GitHub[span_1](start_span)[span_1](end_span).
2. Open the **Actions** tab and run the **Build Lisan Pro APK** workflow (or trigger it via `workflow_dispatch`).
3. Once complete, download the generated APK from the workflow **Artifacts** section.

## Local Development (Optional)

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
