# Changelog

Changes to API Tester by Ali Raza ([alirazapu](https://github.com/alirazapu)), newest first.

## 2.0.1 - 2026-12-22

**Easier to find: adding and editing environments**

- **✎ button beside the environment picker.** It lists every environment to edit, plus *Edit Globals*, *New environment…*, *Manage environments* and *Import environment…*.
- **New entries at the end of the environment dropdown:** *＋ New environment…*, *✎ Edit "current"…*, *☰ Manage environments* and *🌐 Edit Globals…*.
- **👁 quick look improvements.**
  - When no environment is active, it lists the existing ones, so you can pick one there.
  - New *New environment* and *Manage environments* buttons.
- **New environments become active automatically** when none is active yet, so their variables work straight away.
- ***Manage environments* opens the sidebar** on its Environments list, even when the sidebar was hidden.
- **The environment editor explains** how to add a variable (type in the empty last row) and that changes need *Save*.
- **Help › About** links to the project page and the issue tracker.
- **The installer shows the license**, and installs `LICENSE.txt` and `THIRD-PARTY-NOTICES.md` next to the app.

## 2.0.0 - 2026-12-22

First release of the Windows desktop app.

- **Requests:** any HTTP method, params, path variables, headers, and all body types (raw, form-data with files, urlencoded, binary, GraphQL).
- **Variables:** Globals, environments, collection variables, data and local variables with Postman's priority order. `{{variable}}` highlighting, suggestions and 119 dynamic variables.
- **Authorization:** Bearer, Basic, API key, Digest, OAuth 1.0, OAuth 2.0 (four grant types, PKCE, refresh), AWS Signature v4 and JWT, with inheritance from folders and collections.
- **Scripts:** pre-request and test scripts with the `pm` API (Chai, Ajv, lodash, CryptoJS, moment, `pm.sendRequest`).
- **Collection Runner:** iterations, delays, CSV/JSON data files, `setNextRequest`, exportable results.
- **Import and export:**
  - Import: Postman v2.0/v2.1, environments and globals, OpenAPI 3 / Swagger 2, HAR, cURL.
  - Export: Postman v2.1 and full backups.
- **Code snippets** for 13 languages and tools.
- **More tools:** WebSocket client, cookie manager, history and console.
- **Right-click menus and drag and drop** for collections, folders, requests, history, environments and tabs.
- **Connections:** proxy, client certificates, custom CAs and the Windows certificate store.
- **Installer:** per-user (no admin rights), with desktop and Start-menu shortcuts.
