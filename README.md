# Emulator Cloud

GitHub Pages dashboard for temporary Android and Windows GitHub Actions environments.

## Enable GitHub Pages
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/(root)`, then Save.
4. The site URL is `https://forumlchaim-eng.github.io/emulator/`.

## Windows graphical desktop
The Windows workflow starts a temporary Windows runner, TightVNC, a WebSocket bridge, and a Cloudflare Quick Tunnel. The site uses noVNC to display and control the desktop in the browser.

1. In **Settings → Secrets and variables → Actions**, create a repository secret named `VNC_PASSWORD`.
2. Use exactly 8 ASCII letters or digits. VNC's classic password authentication is limited to 8 characters; use a unique temporary password, not a password used anywhere else.
3. Open **Actions → Windows Graphical Desktop → Run workflow** and select 15, 30, or 60 minutes.
4. When the run starts, open its summary and copy the temporary `trycloudflare.com` URL.
5. Open the GitHub Pages site, paste the URL and the VNC password, then connect.
6. The runner, tunnel, and VNC service stop when the selected time ends or the job is cancelled.

### Security and limitations
- This repository is public. Do not put passwords or tokens in source code, workflow inputs, logs, or the run summary.
- The VNC password is stored as an Actions secret. VNC's legacy authentication is limited to 8 characters, so this is a proof of concept, not suitable for sensitive work.
- Cloudflare Quick Tunnel is an external, temporary relay service. No separate server is rented or maintained by you, but this is not literally GitHub-only infrastructure.
- Anyone who obtains the temporary tunnel URL still needs the VNC password. Treat both as confidential and stop the workflow immediately if the URL is exposed.
- The static site cannot securely start a workflow on its own without an authenticated GitHub identity/token. Start the workflow from the GitHub Actions page.
- GitHub-hosted runners are ephemeral CI machines, not persistent cloud PCs. Runtime and availability depend on GitHub plan, quotas, and policy.

## Android
The Android workflow currently launches a headless Android emulator for CI/testing. Browser-based Android screen streaming is not implemented yet.
