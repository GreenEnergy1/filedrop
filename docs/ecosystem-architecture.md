# FileDrop ecosystem architecture

## Repositories

The FileDrop family is being organized as three independently maintained repositories:

| Repository | Responsibility |
| --- | --- |
| [filedrop](https://github.com/GreenEnergy1/filedrop) | Regular folder-based HTTP file server |
| [filedrop-bittorrent-server](https://github.com/GreenEnergy1/filedrop-bittorrent-server) | BitTorrent-oriented file server |
| [Filedrop-client](https://github.com/GreenEnergy1/Filedrop-client) | Shared desktop discovery and connection client |

The two server implementations are separate products. The desktop client is shared infrastructure maintained in its own repository and is not vendored into either server repository.

## Responsibility boundaries

### Server repositories

Each server owns its protocol-specific responsibilities: serving or transferring files, managing its own configuration and runtime, exposing a way for clients to identify and connect to it, and documenting its own security model, operational requirements, and limitations.

The regular server currently uses HTTP to publish a selected directory. Its implementation and security boundaries are documented in [architecture.md](architecture.md).

The BitTorrent server must be documented from its own source before its precise protocol flow, dependencies, configuration, and operational behaviour are described. Those implementation details are intentionally not inferred from the repository name.

### Shared desktop client

The client owns discovery and connection orchestration:

- Discover compatible FileDrop services on the local network.
- Present discovered servers with enough identifying information to distinguish them.
- Check that a selected service is reachable and healthy.
- Open or hand off to the appropriate connection experience.

The client should not implement the actual file-transfer engine for either server. In particular, it should not assume that every server transfers files over HTTP simply because the regular FileDrop server does.

## Standalone desktop client implementation

The shared desktop client is intended to live in [GreenEnergy1/Filedrop-client](https://github.com/GreenEnergy1/Filedrop-client). The repository is now populated with the Electron desktop client, source documentation, and a cross-platform packaging workflow.

### Current client implementation to carry over

- Electron desktop application with Node.js and npm tooling.
- Bonjour/mDNS browsing for the `_filedrop._tcp` DNS-SD service.
- Server entries include the advertised friendly name, stable server ID, address, and port.
- A selected server is checked with an HTTP GET to `/healthz`; the current regular-server response expected by the client is `ok`.
- A successful check opens the server URL through the operating system's default browser.
- The client is a discovery and connection launcher. It does not host a file browser, perform file transfers, or replace the server's web interface.
- Electron's main process owns discovery and connection. A narrow preload bridge exposes only the required actions to a sandboxed renderer; Node integration stays disabled in the renderer.

### Desktop packaging targets

The current Electron packaging configuration targets a Windows NSIS installer, macOS DMG, and Linux AppImage. Builds should run on the corresponding target OS unless cross-build support is explicitly validated. macOS signing and notarization are not currently configured. The current Electron dependency toolchain requires Node.js 22.12 or newer.

### Platform scope

Windows, macOS, and Linux desktop are the current client targets. Android is a separate future client, not an Electron build target. It should reuse the discovery/compatibility contract but will need a platform-appropriate mDNS implementation and UI.


## Compatibility contract

The shared client and server implementations need a small, explicit compatibility contract. At minimum, a discoverable server should provide:

1. A stable service type or a clearly versioned discovery convention.
2. A human-readable display name.
3. A stable server identifier.
4. A connection endpoint and protocol identifier.
5. A health or capability response that lets the client determine whether it can connect.
6. A protocol/version marker so future client releases can handle older or newer servers deliberately.

The regular server currently advertises `_filedrop._tcp.local.` over mDNS/DNS-SD and publishes a friendly name, server ID, and port. Its `/healthz` endpoint is used by the current Electron client. Treat that as the existing regular-server behaviour, not yet as a complete cross-protocol contract.

For the BitTorrent server, do not assume it uses the same service record, health endpoint, or connection semantics until its implementation has been inspected.

## Migration plan

1. Create/populate the standalone `Filedrop-client` repository from the former nested Electron client source and packaging configuration.
2. Maintain the shared-client README, development instructions, and platform packaging workflow in that repository.
3. Keep both server repositories client-agnostic: document the discovery contract and link to the standalone client, but do not vendor client code or Node dependencies.
4. Test discovery and connection against both server implementations before considering the split complete.

## Current status

- The three-repository architecture is implemented: regular server, BitTorrent server, and shared desktop client.
- The nested Electron client has been removed from both server repositories; neither server repository should contain client source or packaging files.
- The standalone `GreenEnergy1/Filedrop-client` repository is live and contains the Electron app, source documentation, and packaging workflow.
- Discovery compatibility and end-to-end connection tests against both servers remain outstanding.


## Current CI note

The initial cross-platform packaging run built the Windows NSIS, macOS DMG, and Linux AppImage outputs, then failed because electron-builder attempted implicit GitHub publishing without `GH_TOKEN`. The client package scripts now pass `--publish never`, and the workflow uses checkout v5 and setup-node v6. The corrected workflow has been pushed; await its completed run before marking all three CI builds verified.
