# Estiva

**Your containers, ship-shape.**

Estiva is a native iPhone and iPad app for managing Docker environments through [Portainer](https://www.portainer.io/), [Dockhand](https://github.com/Finsys/dockhand), or Docker directly — no web view, no backend, no account.

[![Join the TestFlight Beta](https://img.shields.io/badge/TestFlight-Join%20the%20Beta-0D96F6?style=for-the-badge&logo=apple&logoColor=white)](https://testflight.apple.com/join/KYA8vNBW)

🔗 **[Website →](https://edgarclerigo.github.io/estiva/)**

## Screenshots

<table>
  <tr>
    <td><img src="assets/screenshots/iphone-dashboard.webp" width="200" alt="Estiva on iPhone: the Production overview, with one unhealthy and one stopped container at the top"></td>
    <td><img src="assets/screenshots/iphone-container.webp" width="200" alt="Estiva on iPhone: a container with a failing health check, Restart and Stop buttons, CPU and memory charts, and logs"></td>
    <td><img src="assets/screenshots/iphone-stack.webp" width="200" alt="Estiva on iPhone: a stack and its containers"></td>
    <td><img src="assets/screenshots/iphone-newstack.webp" width="200" alt="Estiva on iPhone: the New Stack form"></td>
  </tr>
  <tr>
    <td align="center">See what needs attention</td>
    <td align="center">Health, CPU, memory and logs</td>
    <td align="center">Every stack, under control</td>
    <td align="center">Deploy from Git or a compose file</td>
  </tr>
</table>

<p align="center">
  <img src="assets/screenshots/ipad-container.png" width="560" alt="Estiva on iPad: the server list beside a container’s details">
</p>

These are from the built-in demo, so you can try the same screens without a server.

## What it does

- **Add as many servers as you run** — home lab, staging, production — each with its own credentials, stored in the Keychain and used only with the server you told it about. Optional iCloud Sync shares them between your own devices.
- **See the whole environment at once** — a dashboard per environment: stack count, container health, image count and disk usage, volumes, and networks.
- **Full container control** — start, stop, restart, pause, or recreate, right where you're looking at the container.
- **Live numbers and logs** — CPU and memory as they change, and the container's logs.
- **Locked with Face ID** — Face ID, Touch ID, or your passcode is needed to open a server.
- **Try it without a server** — a built-in demo with sample data.
- **Stacks, from Git or a compose file** — add one from a Git repository or by pasting a compose file, then rebuild or delete it.
- **Find anything, fast** — search across stacks, containers, and images from the dashboard or within any list.
- **Built native, not bolted on** — 100% SwiftUI, an adaptive layout that's genuinely useful on iPad, and 16 languages.

## Providers

One app, whatever you run — mix Portainer, Dockhand, and plain Docker in the same list.

## Privacy

Estiva doesn't have a server of its own. Credentials live in the iOS Keychain on your device and, only if you turn on iCloud Sync, in your own iCloud Keychain. There's no analytics, no crash reporting service, and no third-party SDKs. It talks directly to the server you point it at, nothing in between. Full details: [Privacy Policy](https://edgarclerigo.github.io/estiva/privacy.html).

## Status

Open beta on [TestFlight](https://testflight.apple.com/join/KYA8vNBW) — no waitlist. Public App Store release coming soon. See [what's new](https://edgarclerigo.github.io/estiva/changelog.html).

## Help

See the [support page](https://edgarclerigo.github.io/estiva/support.html).

## About this repo

This repository hosts Estiva's public landing page (via GitHub Pages) and serves as the place to leave feedback. The app's source lives in a private repository, so **please use [Issues](https://github.com/edgarclerigo/estiva/issues)** here for bug reports and feature requests rather than opening a PR.

---

© 2026 Estiva. Not affiliated with or endorsed by Portainer.io or Dockhand.
