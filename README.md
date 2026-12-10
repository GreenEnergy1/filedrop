# FileDrop

**A lightweight, self-hosted file-sharing server for your local network.**

FileDrop turns a folder on your computer into a simple browser-accessible downloads page. It supports direct downloads, on-demand SHA-256 checksums, and automatic LAN discovery through mDNS/DNS-SD.

This repository contains the **HTTP server only**. The shared desktop discovery app lives in [FileDrop Client](https://github.com/GreenEnergy1/filedrop-client), while torrent generation and optional qBittorrent seeding are handled by [FileDrop BitTorrent Server](https://github.com/GreenEnergy1/filedrop-bittorrent-server).

> **Security notice:** FileDrop has no user authentication or TLS. Anyone who can reach the server can list and download its shared files. Use it on a trusted network and never expose its port to the public internet.

<div align="center">

[Quick start](#quick-start) · [Features](#features) · [Configuration](#configuration) · [Architecture](docs/architecture.md) · [Protocol](docs/protocol.md) · [Contributing](#contributing) · [Issues](https://github.com/GreenEnergy1/filedrop/issues)

</div>

## Features

- **Simple sharing:** publish a selected folder through a browser-based file index.
- **Recursive listing:** include nested folders, sort by most recently modified, and filter by filename.
- **Direct downloads:** download files with one click.
- **Integrity checks:** calculate SHA-256 checksums on demand, with an in-memory cache.
- **Safer path handling:** exclude hidden files and reject paths outside the configured share.
- **LAN discovery:** advertise the server over mDNS/DNS-SD for the FileDrop desktop client.
- **Service support:** run in the background with Windows NSSM, Linux systemd, or a macOS LaunchAgent.

## Quick start

### Requirements

- Python 3.10 or newer
- Dependencies listed in [requirements.txt](requirements.txt)
- A folder of files you want to share
- A local network that permits HTTP traffic and, for discovery, multicast DNS

### Start the server

The launchers create a virtual environment, install dependencies, and guide you through selecting a folder on first run. The selected path is saved in \`settings.json\`.

**Windows**

\`\`\`bat
run.bat
\`\`\`

**Linux / macOS**

\`\`\`bash
chmod +x run.sh
./run.sh
\`\`\`

By default, FileDrop listens on \`0.0.0.0:1080\`. Visit [http://localhost:1080](http://localhost:1080) on the host, or connect using the host's LAN address from another device.

To change the shared folder later:

\`\`\`bash
python setup.py
\`\`\`

Restart the server after changing the folder.

## Configuration

Environment variables override defaults and, where applicable, the saved folder selection.

| Variable | Default | Description |
| --- | --- | --- |
| \`FILEDROP_DIR\` | Saved setup choice, otherwise \`./files\` | Directory to share |
| \`FILEDROP_HOST\` | \`0.0.0.0\` | Network interface to bind |
| \`FILEDROP_PORT\` | \`1080\` | HTTP port |
| \`FILEDROP_TITLE\` | \`FileDrop\` | Page heading |
| \`FILEDROP_NAME\` | Hostname-based name | Name advertised over mDNS |

A persistent server ID is stored in \`settings.json\` and included in discovery metadata.

## Run as a background service

- **Windows:** Run \`install_service.bat\` as Administrator. NSSM must be on your \`PATH\` or beside the script.
- **Linux:** Run \`chmod +x install_service.sh && ./install_service.sh\` to install a systemd user service.
- **macOS:** Run \`chmod +x install_service.sh && ./install_service.sh\` to install a per-user LaunchAgent.

The Linux service starts with your user session. To keep it running after logout and start it at boot, enable lingering with \`sudo loginctl enable-linger "$USER"\`.

Remove the service using \`uninstall_service.bat\` on Windows or \`./uninstall_service.sh\` on Linux/macOS. These scripts do not remove your shared files or settings.

## Network and security

- FileDrop has no authentication or authorization: anyone with access to the server can browse and download shared files.
- Do not expose the HTTP port publicly or forward it through your router.
- mDNS discovery is not a security boundary or proof that a server is trusted.
- Guest Wi-Fi, VLANs, client isolation, firewalls, and VPNs may prevent discovery even when HTTP access works.
- Hidden files and directories are excluded from listings and requests; requested paths are checked against the configured share directory.

## Project boundaries

FileDrop is a straightforward folder publisher, not a cloud drive or user-management platform. Its desktop companion discovers servers and opens them in the system browser; it does not embed the file interface.

- [FileDrop Client](https://github.com/GreenEnergy1/filedrop-client) — Electron LAN discovery launcher
- [FileDrop BitTorrent Server](https://github.com/GreenEnergy1/filedrop-bittorrent-server) — torrent generation and optional qBittorrent seeding
- [Architecture](docs/architecture.md) — server internals
- [Ecosystem architecture](docs/ecosystem-architecture.md) — how the projects fit together
- [Shared protocol](docs/protocol.md) — discovery, health check, and browser handoff contract

## Contributing

Contributions, bug reports, documentation improvements, and thoughtful feature proposals are welcome.

1. Check the [open issues](https://github.com/GreenEnergy1/filedrop/issues) before starting larger changes.
2. For substantial work, open an issue first so we can discuss the approach.
3. Keep pull requests focused, explain the motivation and behavior change, and include steps to reproduce or verify it.
4. Avoid adding dependencies or changing the shared discovery protocol without explaining the trade-offs and updating the relevant documentation.

If you're unsure where to start, an issue describing the problem or idea is a great first contribution.

## License

No root-level license file is currently present. Until a license is added, do not assume the code is licensed for reuse or redistribution.

---

<p align="center"><sub>FILEDROP — SHARE LOCALLY. KEEP CONTROL.</sub></p>