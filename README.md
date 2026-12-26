# Emulator Cloud

A GitHub Pages dashboard for launching temporary Android and Windows GitHub Actions runners.

## Enable GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/(root)`, then Save.
4. The site will be published at `https://forumlchaim-eng.github.io/emulator/`.

## Start a session
Open the dashboard, choose Android or Windows, then select **Run workflow** on GitHub Actions and choose a duration (15, 30, or 60 minutes).

## Important limitations
- GitHub Actions runners are temporary CI machines, not persistent cloud desktops.
- These workflows validate/prepare the environment and keep the job active for the selected duration. They do **not** provide interactive screen streaming, remote mouse/keyboard control, or a persistent emulator.
- Android uses a headless emulator on an Ubuntu runner. Windows uses a hosted Windows runner.
- Actual available runtime and billing depend on repository visibility, account plan, usage limits, and GitHub policy. Workflow timeout is capped at 65 minutes as a safety limit.
- The dashboard deliberately contains no Personal Access Token. Never put a GitHub token in client-side website code. Programmatic workflow dispatch requires a secure authenticated backend or GitHub App.

## Repository
https://github.com/forumlchaim-eng/emulator
