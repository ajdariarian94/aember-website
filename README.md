# aember website

The website of [aember](https://github.com/ajdariarian94/aember), live at
**<https://ajdariarian94.github.io/aember-website/>**: what aember is, its
features and hardware, getting started, install (Raspberry Pi 4 SD card,
x86-64 USB stick), a configurator (preview) and a demo that replays real
recorded sessions (console and screen).

A static React site (Vite + TypeScript): no backend, any static host works.

## Develop

On the host: `./tools/scripts/prerequisites.sh`, then open the folder in VS
Code and choose "Reopen in Container" (it pulls
`ghcr.io/ajdariarian94/aember-website-dev:latest`).

```sh
aember dev               # http://localhost:5173, hot reload
aember test [--e2e]      # unit tests (+ build and Playwright)
aember build             # → dist/
aember record            # record the demo scenes again (aember dev container running)
aember --help
```

Every push to `main` is tested and published to GitHub Pages
(`.github/workflows/pages.yml`).

Details (recordings, install page, configurator, conventions):
[AGENTS.md](AGENTS.md).
