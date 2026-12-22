# Security policy

## Supported versions

Only the [latest release](https://github.com/alirazapu/apitester-desktop/releases/latest) gets fixes. Please update before reporting.

## Reporting a vulnerability

Please **do not** open a public issue for a security problem. Report it privately to the maintainer, Ali Raza ([alirazapu](https://github.com/alirazapu)), instead:
**[Report a vulnerability](https://github.com/alirazapu/apitester-desktop/security/advisories/new)** (this repository's *Security* tab).

Describe the problem, how to reproduce it, and what an attacker could do with it. You will get an answer as soon as possible, and credit in the release notes if you want it.

## How API Tester handles your data

- **Local storage.** All data is stored on your own PC in `%APPDATA%\API Tester\data`, as plain JSON files, tokens and passwords included. Anyone who can read your Windows user folder can read them.
- **No outgoing connections of its own.** The app connects only to the servers you send requests to. That includes OAuth token URLs and anything your scripts call with `pm.sendRequest`.
- **Scripts.** Pre-request and test scripts run in a separate JavaScript context, with the `pm` API, a fixed set of libraries and no file or system functions. That context is **not a hardened security sandbox**, so **only import and run collections and scripts from sources you trust**, as you would with any API client.
- **Rendering.** Response previews render HTML with scripts disabled.
