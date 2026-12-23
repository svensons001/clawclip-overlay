# Clowy ClawClip AppImage

Standalone Linux x86_64 desktop client for the ClawClip Core reviewer UI.

## Build

Requirements: Node.js >=22.12.0, npm, x86_64 Linux and the system OpenSSH client for tunnel mode.

    npm ci
    npm run dist:appimage

Output: `release/0.8.6/Clowy-ClawClip-0.8.6-x86_64.AppImage`.

## Connection

Direct mode is restricted to loopback (defaults to `http://127.0.0.1:4317/`). SSH mode uses system OpenSSH and the user's SSH configuration (including host aliases and ProxyJump/ProxyCommand routes; the default port 22 leaves the configured SSH port intact) to forward to `127.0.0.1:4317` on the SSH server. The Core must listen on loopback there and expose `/healthz` and `/review`. The app contains no SSH credentials or reviewer token.

The first SSH connection displays the server's SHA-256 host-key fingerprint. Independently verify it before confirming. OpenSSH enforces strict checking against only the exact key selected for this connection; other saved host pins cannot authorize it. An optional account password is used only for direct SSH connections through a private local Askpass socket. Password authentication is disabled whenever ProxyJump or ProxyCommand is configured, because OpenSSH does not let the app distinguish all forwarded Askpass prompts safely; use SSH keys or an agent for these routes.

Configuration, pinned keys and the Electron profile are stored in the ClawClip app's own user-data directory. Reviewer login and authorization remain the Core's responsibility. This app does not provide OpenClaw Gateway functions.

## License

This repository version is licensed under the PolyForm Noncommercial License 1.0.0; see [LICENSE](./LICENSE).

Earlier revisions remain subject to the licenses under which they were offered. This change does not revoke rights already granted.
<<<END_EXTERNAL_UNTRUSTED_CONTENT id="793e8c5861df0168">>>

## Licensing

Noncommercial use is permitted under the [PolyForm Noncommercial License 1.0.0](LICENSE). Commercial use requires a separate written license from Sven Hotzkow. See [LICENSE-COMMERCIAL.md](LICENSE-COMMERCIAL.md) for how to request one; commercial use is not authorized until approval is confirmed in writing.

## Dispatch workflow status

Maintainers can check the status of issue dispatch workflow runs in this repository's Actions tab.
