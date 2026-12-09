# Architecture

This document describes the implementation currently present in the repository. It is an architectural map, not a guarantee that every network or platform configuration behaves identically.

## System overview

The project has two applications that meet at a small discovery protocol:

1. A Python HTTP server publishes a selected directory.
2. An Electron desktop client discovers server advertisements on the local network and opens a selected server in the default browser.

```text
                    Local network
                         |
             mDNS / DNS-SD advertisement
                         |
        +----------------+----------------+
        |                                 |
  FileDrop server                       Electron client
  Python / Flask                     Electron / Node
  Waitress HTTP                      Bonjour discovery
        |                                 |
  configured folder                  discovered server list
        |                                 |
  index / download / checksum       GET /healthz
        |                                 |
        +---------- HTTP server ----------+
                                          |
                                system browser opens /
```

## Server

### Startup and configuration

- `run.bat` and `run.sh` create a virtual environment if needed, install `requirements.txt`, run first-time setup when `settings.json` is absent, then launch `app.py`.
- `config.py` loads JSON settings and environment overrides.
- `FILEDROP_DIR` takes precedence over the saved folder path.
- A UUID server ID is generated once and persisted in `settings.json`.
- The Flask app resolves the configured share directory and creates it if it does not exist.

### HTTP routes

| Route | Behaviour |
| --- | --- |
| `/` | Lists share contents and renders the downloads page |
| `/download/<path>` | Sends a file as an attachment |
| `/checksum/<path>` | Returns a JSON SHA-256 digest |
| `/healthz` | Returns plain-text `ok` for client health checks |

File enumeration is recursive. Hidden path components are skipped, results are sorted by modification time descending, and each entry includes a relative path, byte size, display size, and modification timestamp.

The path resolver rejects absolute paths, hidden paths, missing files, and resolved targets outside the configured share directory. Downloads use Flask's `send_from_directory`.

### Checksum cache

SHA-256 is computed in 1 MiB chunks when requested. Results are cached in process memory using a key composed of the relative path, nanosecond modification time, and file size. A changed size or modification time produces a new cache key.

### HTTP serving and discovery lifecycle

When `app.py` runs as the main program, it:

1. Configures application logging.
2. Starts a `ServiceAdvertisement`.
3. Serves Flask through Waitress using the configured host and port (eight threads).
4. Withdraws the mDNS service and closes the Zeroconf instance when the serving loop exits.

The mDNS service type is `_filedrop._tcp.local.`. The advertisement includes IPv4 addresses, port, friendly name, persistent server ID and root path. If a LAN address cannot be determined, discovery is unavailable but the HTTP server can still run.

## Discovery client

### Main process

`client/src/main.js` owns the Electron window and discovery lifecycle.

- Bonjour browses for `_filedrop._tcp` services.
- Service records are normalized to a server ID, friendly name, address and port.
- The current list is held in a Map keyed by the advertised ID.
- A selected server is checked with an HTTP GET to `/healthz`, with a 2.5-second timeout.
- A successful check opens the server URL through Electron's `shell.openExternal`.

The client accepts an IPv4 or IPv6 address from service records and brackets IPv6 literals when constructing the URL.

### Renderer boundary

- `preload.js` exposes only scan, connect, server-update and error callbacks through `contextBridge`.
- `index.html` loads the renderer with a restrictive local content security policy.
- `renderer.js` renders server cards, selection, scan state and connection feedback.
- The BrowserWindow uses context isolation, disables Node integration, enables sandboxing, blocks new-window requests, and prevents renderer navigation.

This separation keeps Node and Electron APIs out of the renderer's page context.

## Windows service installation

`install_service.bat` registers the server process with NSSM, configures automatic startup and restart-on-failure, sets the working directory, configures log rotation, and creates inbound firewall rules for the HTTP port and mDNS. `uninstall_service.bat` stops and removes the service and removes the named TCP firewall rule.

The service scripts are Windows-specific; the Python server launchers are the cross-platform path currently documented by the repository.

## Security model and limitations

- The server has no user authentication, access control, upload route, or per-file permissions layer.
- Anyone who can reach the HTTP listener can browse and download every non-hidden file in the share.
- Hidden-file exclusion is a convenience boundary, not a substitute for choosing a safe share directory.
- Path resolution protects against ordinary traversal attempts and symlink targets resolving outside the share root. Filesystem race conditions and unusual mount setups are not comprehensively tested by a test suite in this repository.
- mDNS is discovery only. It does not authenticate the server or encrypt traffic.
- HTTP traffic is unencrypted.
- The client health check confirms only that the endpoint responds with the expected body; it does not establish server identity cryptographically.
- Multicast restrictions can make discovery fail even if direct HTTP access works.

## Implementation map

| File | Responsibility |
| --- | --- |
| `app.py` | Flask routes, file listing, path resolution, download, checksum, Waitress startup |
| `config.py` | Environment configuration, settings JSON, server ID |
| `discovery.py` | mDNS/DNS-SD advertisement |
| `setup.py` | Shared-folder selection |
| `templates/index.html` | Server downloads page and client-side filter/checksum interaction |
| `static/style.css` | Server page styles |
| `client/src/main.js` | Electron main process, Bonjour, health check, browser launch |
| `client/src/preload.js` | Context-isolated IPC API |
| `client/src/renderer.js` | Discovery UI state and rendering |
| `client/src/index.html` | Desktop client document and CSP |
| `client/src/style.css` | Desktop client styles |
