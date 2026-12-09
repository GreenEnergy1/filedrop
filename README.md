# FileDrop

A lightweight, self-hosted file distribution server with a desktop LAN discovery client. The server turns a chosen folder into a simple downloads page; nearby devices can discover it over mDNS and open it in their browser.

The repository currently contains two cooperating pieces:

- **Server:** Python, Flask and Waitress. Serves files, provides on-demand SHA-256 checksums, and advertises itself on the local network.
- **Discovery client:** Electron desktop app. Finds compatible servers on the LAN, checks that a selected server is healthy, then opens it in the system browser.

> **Important:** This is an unauthenticated file-sharing server. Anyone who can reach its web interface can list and download the files in the configured folder. Keep it on a trusted network and do not expose its port to the public internet.

<div align="center">

[**Server source**](app.py) · [**Discovery client**](client/) · [**Architecture**](docs/architecture.md) · [**Client guide**](client/README.md) · [**Issues**](https://github.com/GreenEnergy1/filedrop/issues)

</div>

## What it does

### File server

- Serves files from a folder you select during first-run setup.
- Includes files in nested folders, newest modified first.
- Provides a browser-based file list with name filtering and one-click downloads.
- Calculates SHA-256 checksums on demand and caches results against file modification time and size.
- Excludes hidden files and directories (names beginning with a dot).
- Rejects paths outside the configured share directory.
- Runs with Waitress rather than Flask's development server.
- Can run as a background service on Windows (NSSM), Linux (systemd), and macOS (LaunchAgent).

### LAN discovery

- Advertises the server as `_filedrop._tcp.local.` using mDNS/DNS-SD.
- Publishes a friendly name, stable server ID, and port in service metadata.
- The Electron client scans for those advertisements and displays discovered servers.
- Before opening a server, the client checks its `/healthz` endpoint.
- The selected server opens in the user's default browser; the desktop client is a discovery launcher, not a second file browser.

## Repository layout

```text
filedrop/
├── app.py                    # Flask routes, file listing, downloads, checksums
├── config.py                 # Environment config and persistent server identity
├── discovery.py              # mDNS/DNS-SD service advertisement
├── setup.py                  # First-run share-folder selection
├── requirements.txt          # Python dependencies
├── templates/
│   └── index.html            # Server downloads page
├── static/
│   ├── style.css             # Server page styles
│   └── img/                  # Branding assets
├── client/
│   ├── package.json          # Electron scripts and packaging config
│   ├── package-lock.json
│   └── src/
│       ├── main.js           # Electron window, discovery and connection
│       ├── preload.js        # Narrow renderer IPC bridge
│       ├── renderer.js       # Server list and interaction
│       ├── index.html
│       └── style.css
├── run.bat / run.sh          # Local server launchers
├── install_service.bat       # Windows NSSM service installer
└── uninstall_service.bat     # Windows service removal
```

## Requirements

### Server

- Python 3.10 or newer
- Dependencies in `requirements.txt` (Flask, Waitress and zeroconf)
- A folder containing files to share
- A network that permits local HTTP traffic; multicast DNS is needed for automatic discovery

### Desktop discovery client

- Node.js 20 or newer (the Electron dependency may impose a newer runtime requirement during development)
- npm
- Windows, macOS or Linux desktop environment

## Run the server

On first run, the launcher creates a virtual environment, installs Python dependencies and asks which folder to share. The selected path is saved in `settings.json`.

**Windows**

```bat
run.bat
```

**Linux / macOS**

```bash
chmod +x run.sh
./run.sh
```

The server listens on `0.0.0.0:1080` by default. Open `http://localhost:1080` on the host machine, or use its LAN address from another device.

To change the shared folder later:

```bash
python setup.py
```

Restart the server after changing the folder.

## Run the discovery client

```bash
cd client
npm install
npm start
```

Choose **Scan** to find servers on the current LAN. Select one and choose **Connect** to run the health check and open the server page in the system browser.

See [client/README.md](client/README.md) for packaging commands.

## Run as a background service

The server can run under each platform's native service manager:

- **Windows:** Run `install_service.bat` as Administrator. NSSM must be on `PATH` or beside the script.
- **Linux:** Run `chmod +x install_service.sh && ./install_service.sh`. This installs a systemd user service.
- **macOS:** Run `chmod +x install_service.sh && ./install_service.sh`. This installs a per-user LaunchAgent that starts when you log in.

The Linux service starts with your user session. To keep it running after logout and start it at boot, enable lingering with `sudo loginctl enable-linger "$USER"`. The Linux and macOS installer creates a virtual environment, installs dependencies, and performs first-run folder setup before registering the service.

Remove the service with `uninstall_service.bat` on Windows or `./uninstall_service.sh` on Linux/macOS. These scripts do not delete your shared files or settings.

## Configuration

Environment variables override defaults and, where applicable, the saved folder choice.

| Variable | Default | Purpose |
| --- | --- | --- |
| `FILEDROP_DIR` | Saved setup choice, otherwise `./files` | Folder to share |
| `FILEDROP_HOST` | `0.0.0.0` | Network interface to bind |
| `FILEDROP_PORT` | `1080` | HTTP port |
| `FILEDROP_TITLE` | `FileDrop` | Heading shown on the downloads page |
| `FILEDROP_NAME` | Hostname-based name | Friendly name advertised over mDNS |

A persistent server ID is generated and stored in `settings.json`. It is included in discovery metadata so clients can distinguish servers with similar names.

## Security and network behaviour

- **No authentication or authorization:** anyone who can reach the server can list and download all non-hidden files in the share.
- **Do not port-forward it:** the project is intended for trusted local networks, not public exposure.
- Hidden path components are excluded from listings and requests.
- The server resolves requested paths and rejects targets outside the configured share directory.
- The desktop client uses Electron context isolation, disables Node integration in the renderer, applies a restrictive local content security policy, and exposes a small preload API.
- LAN discovery depends on multicast DNS. Guest Wi-Fi, VLANs, client isolation, host firewalls, and some VPNs can prevent discovery even when the server is otherwise reachable.
- Discovery is not authentication; a discovered service should not be treated as trusted solely because it advertises the expected service type.

## Known boundaries

- The desktop client opens the server in the system browser; it does not embed the downloads page.
- The current server is a simple folder publisher, not a user-managed cloud drive.
- Checksums are calculated on demand and held in an in-memory cache for the current process.
- The server ID persists in local `settings.json`; deleting that file causes a new ID to be generated.
- Native service installation is available on Windows, Linux, and macOS. Linux uses systemd; macOS uses a per-user LaunchAgent.

## License

No root-level license file was found during this documentation pass. Until a license is added, do not assume the code is licensed for reuse or redistribution.

---

<p align="center"><sub>FILEDROP — SHARE LOCALLY. KEEP CONTROL.</sub></p>
