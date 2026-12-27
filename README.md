# Drydock

**Your containers, ship-shape.**

Drydock is a native iPhone, iPad, and Mac app for managing Docker environments through [Portainer](https://www.portainer.io/), [Dockhand](https://github.com/Finsys/dockhand), or Docker directly — no web view, no backend, no account.

[![Join the TestFlight Beta](https://img.shields.io/badge/TestFlight-Join%20the%20Beta-0D96F6?style=for-the-badge&logo=apple&logoColor=white)](https://testflight.apple.com/join/KYA8vNBW)

🔗 **[drydock.app landing page →](https://edgarclerigo.github.io/drydocker/)**

## What it does

- **Add as many servers as you run** — home lab, staging, production — each with its own credentials, stored in the Keychain and used only with the server you told it about. Optional iCloud Sync shares them between your own devices.
- **See the whole environment at once** — a dashboard per environment: stack count, container health, image count and disk usage, volumes, and networks.
- **Full container control** — start, stop, restart, pause, or recreate, right where you're looking at the container.
- **Live numbers and logs** — CPU and memory as they change, and the container's logs.
- **Locked with Face ID** — Face ID, Touch ID, or your passcode is needed to open a server.
- **Try it without a server** — a built-in demo with sample data.
- **Stacks, from Git or a compose file** — add one from a Git repository or by pasting a compose file, then rebuild or delete it.
- **Find anything, fast** — search across stacks, containers, and images from the dashboard or within any list.
- **Built native, not bolted on** — 100% SwiftUI, an adaptive layout that's genuinely useful on iPad and Mac, and 16 languages.

## Providers

One app, whatever you run — mix Portainer, Dockhand, and plain Docker in the same list.

## Privacy

Drydock doesn't have a server of its own. Credentials live in the iOS/macOS Keychain on your device and, only if you turn on iCloud Sync, in your own iCloud Keychain. There's no analytics, no crash reporting service, and no third-party SDKs. It talks directly to the server you point it at, nothing in between. Full details: [Privacy Policy](https://edgarclerigo.github.io/drydocker/privacy.html).

## Status

Open beta on [TestFlight](https://testflight.apple.com/join/KYA8vNBW) — no waitlist. Public App Store release coming soon.

## Help

See the [support page](https://edgarclerigo.github.io/drydocker/support.html).

## About this repo

This repository hosts Drydock's public landing page (via GitHub Pages) and serves as the place to leave feedback. The app's source lives in a private repository, so **please use [Issues](https://github.com/edgarclerigo/drydocker/issues)** here for bug reports and feature requests rather than opening a PR.

---

© 2026 Drydock. Not affiliated with or endorsed by Portainer.io or Dockhand.
