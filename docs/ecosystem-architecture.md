# FileDrop ecosystem architecture

## Repositories

The FileDrop family is being organized as three independently maintained repositories:

| Repository | Responsibility |
| --- | --- |
| [filedrop](https://github.com/GreenEnergy1/filedrop) | Regular folder-based HTTP file server |
| [filedrop-bittorrent-server](https://github.com/GreenEnergy1/filedrop-bittorrent-server) | BitTorrent-oriented file server |
| [Filedrop-client](https://github.com/GreenEnergy1/Filedrop-client) | Shared desktop discovery and connection client |

The two server implementations are separate products. The desktop client is shared infrastructure and should not be duplicated or nested permanently inside either server repository.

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

1. Create the standalone `Filedrop-client` repository.
2. Move the existing Electron client source and packaging configuration into it. Preserve Git history if practical; otherwise retain a clear migration note and source attribution.
3. Update the client documentation so it describes the shared-client role rather than a client bundled with one server.
4. Update the regular server to link to the standalone client and remove the nested client only after the new repository is verified.
5. Inspect and document the BitTorrent server from source, then add its compatibility details to this document.
6. Test discovery and connection against both server implementations before considering the split complete.

## Current status

- The regular HTTP server and its nested Electron discovery client are documented in this repository.
- The target three-repository architecture is agreed.
- The BitTorrent repository's source files were not accessible through the connected GitHub file interface during this documentation pass. Its implementation-specific documentation remains pending source access.
- The standalone client repository has not yet been created, and the nested client has not yet been removed. Do not treat the migration as complete.
