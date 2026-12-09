# Filedrop Discovery Client

The desktop client is a LAN discovery launcher for the FileDrop/Filedrop server. It finds compatible servers advertising the `_filedrop._tcp.local.` DNS-SD service, shows their friendly names and addresses, checks a selected server's health endpoint, and opens it in the system browser.

It does **not** embed the downloads interface or transfer files itself; the browser handles the server UI and downloads.

## Current implementation

- Electron desktop application.
- Bonjour/mDNS service discovery through the `bonjour` package.
- Displays server name, address, port and persistent server ID.
- Checks `GET /healthz` and expects the response body `ok` before connecting.
- Opens the selected server with Electron's external URL handler.
- Uses a context-isolated preload bridge, renderer sandboxing, disabled Node integration, and a restrictive local content security policy.

## Requirements

- Node.js 22.12 or newer (the resolved Electron toolchain declares this minimum).
- npm.
- Windows, macOS or Linux desktop environment.
- A local network that allows multicast DNS between the client and server.

## Develop

From this directory:

```sh
npm ci
npm start
```

Choose **Scan** to discover servers. Select a result and choose **Connect** to check its health and open it in your default browser.

## Package

Run the build command on the target operating system:

```sh
npm run dist:win
npm run dist:mac
npm run dist:linux
```

The configured targets are Windows NSIS installer, macOS DMG, and Linux AppImage. Output is written to `dist/`. Cross-building is not guaranteed. macOS signing and notarization are not configured in the current project.

## Discovery troubleshooting

- Confirm the server is running and its mDNS advertisement has started.
- Put the client and server on the same LAN segment.
- Check host firewalls and router settings for multicast DNS (UDP 5353).
- Guest Wi-Fi, client isolation, VLAN boundaries and VPN software may block discovery.
- If discovery fails, try opening the server's LAN URL directly in a browser. Discovery failure does not necessarily mean the HTTP server is down.

## Relationship to the server

The server implementation and protocol are documented in the repository [README](../README.md) and [architecture notes](../docs/architecture.md). The server's stable ID and friendly name are included in its DNS-SD TXT properties.
