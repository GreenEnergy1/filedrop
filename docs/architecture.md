# Architecture

This document describes the regular FileDrop server and its integration boundary with the separately maintained desktop client.

## System overview

The FileDrop ecosystem has three repositories:

- `GreenEnergy1/filedrop`: this regular HTTP server.
- `GreenEnergy1/filedrop-bittorrent-server`: the BitTorrent-enabled server.
- `GreenEnergy1/Filedrop-client`: the shared desktop discovery client, to be populated separately.

This repository contains server code only. The desktop client is not nested or vendored here.

```text
                         Local network
                              |
                    mDNS / DNS-SD advertisement
                              |
               +--------------+--------------+
               |                             |
        FileDrop HTTP server          Shared desktop client
          Python / Flask                Electron / Node
            Waitress                  Bonjour discovery
               |                             |
        configured folder             discovered server list
               |                             |
       index / download / checksum      GET /healthz
               |                             |
               +-------- HTTP connection ---+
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

When `app.py` runs as the main program, it configures logging, starts a `ServiceAdvertisement`, serves Flask through Waitress, and withdraws the mDNS service when the serving loop exits.

The mDNS service type is `_filedrop._tcp.local.`. The advertisement includes IPv4 addresses, port, friendly name, persistent server ID and root path. If a LAN address cannot be determined, discovery is unavailable but the HTTP server can still run.

## Shared desktop client boundary

The shared Electron client is maintained separately in [GreenEnergy1/Filedrop-client](https://github.com/GreenEnergy1/Filedrop-client). It is not part of this repository.

The existing client implementation to carry into that repository:

- Browses for `_filedrop._tcp` services using Bonjour/mDNS.
- Normalizes service records into a server ID, friendly name, address and port.
- Checks the selected server with an HTTP GET to `/healthz`, with a 2.5-second timeout.
- Opens a healthy server URL using the operating system's default browser.
- Uses Electron's main process for discovery and connection; a narrow preload bridge exposes only required operations to a sandboxed renderer.
- Disables Node integration in the renderer, applies a restrictive content security policy, blocks new-window requests, and prevents renderer navigation.

The client is a discovery launcher, not an embedded file browser or transfer engine. Client source, Node dependencies, packaging configuration, and client-specific build documentation belong exclusively in the standalone client repository. The planned client repository has not yet been populated or verified.

## Cross-platform service installation

The server supports native service managers: Windows uses NSSM through the batch installers, Linux uses a systemd user service, and macOS uses a per-user LaunchAgent through `service.py` and the shell scripts. These integrations are implemented but still require platform-level installation tests.

## Security model and limitations

- The server has no user authentication, access control, upload route, or per-file permissions layer.
- Anyone who can reach the HTTP listener can browse and download every non-hidden file in the share.
- Hidden-file exclusion is a convenience boundary, not a substitute for choosing a safe share directory.
- Path resolution protects against ordinary traversal attempts and symlink targets resolving outside the share root. Filesystem race conditions and unusual mount setups are not comprehensively tested.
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
| `service.py` | Linux systemd and macOS LaunchAgent registration/removal |
| `install_service.sh`, `uninstall_service.sh` | Linux/macOS service setup and removal |
| `install_service.bat`, `uninstall_service.bat` | Windows NSSM service setup and removal |

## Shared protocol specification

The current shared contract, including compatibility with the BitTorrent server and the remaining runtime test checklist, is documented in [protocol.md](protocol.md).
