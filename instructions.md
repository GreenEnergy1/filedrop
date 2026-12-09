# Agent Instructions

## Start of each session

1. Read this file, then read `plan.md` and the relevant project files before editing.
2. Treat `plan.md` as the product plan and follow its delivery order. If the user changes direction, update the plan to match before implementing the new direction.
3. Check the current working tree and preserve existing user changes. Keep work focused on the active stage.
4. Do not build a later-stage feature unless the user asks or the plan explicitly makes it part of the active stage.

## Project rules

- The server is the existing Flask/Waitress app. Keep it intended for a trusted LAN; discovery does not provide authentication.
- The discovery service is `_filedrop._tcp.local`; retain the stable server ID, friendly name, advertised port, and `/healthz` check contract.
- The shared desktop client is maintained in the separate `GreenEnergy1/Filedrop-client` repository. This server repository must not contain client source, Node dependencies, or client build configuration. The client scans on demand and opens a healthy server in the system browser.
- Client UI and visual decisions belong in the standalone client repository; keep its UI coherent with FileDrop branding without coupling its source to this server.
- Android is a planned separate packaging/runtime iteration. Preserve the DNS-SD contract and keep the UI flow simple so the Android client can share the experience.
- When coordinating changes with the standalone Electron client, preserve renderer isolation and expose only narrow, validated operations through its preload bridge.
- Use `settings.json` for persistent server settings and preserve existing keys when updating it.
- Keep `README.md`, `docs/architecture.md`, and `plan.md` consistent with implemented server behavior. Keep client-specific documentation in the standalone client repository.

## End-of-session handoff

This file is the single current handoff, not an append-only diary. At the end of each implementation session:

1. Replace the **Current Handoff** section below with the new current state, completed work, constraints discovered, and the next concrete task.
2. Remove obsolete session-specific notes instead of accumulating them. Keep the stable project rules above.
3. Update `plan.md` when scope, decisions, or delivery status changes; do not erase its product requirements or future-stage ideas.
4. Report what changed, what was checked, and any checks blocked by missing tools or environment.

## Current Handoff

- Server discovery stage is implemented in the working tree: port `1080`, persistent server ID, mDNS advertisement, and Windows firewall guidance.
- The Electron client source has been separated from this repository and is intended to live in `GreenEnergy1/Filedrop-client`; its standalone upload/build validation is pending. Android still needs its own compatible runtime and discovery adapter.
- No Node/npm runtime was available in the previous session, so dependency installation, launch, and packaging were not verified. Check tool availability before attempting those steps.
- Next: validate server startup and service installation across Windows, Linux, and macOS; once the standalone client repository is populated, validate discovery against this server.
