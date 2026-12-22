# API Tester

*By Ali Raza ([@alirazapu](https://github.com/alirazapu))*

**A free, offline API client for Windows.** Build and send HTTP requests, organise them in collections, switch between environments, write tests and run whole collections, all on your own PC. It works like Postman, without an account, cloud sync or telemetry.

![API Tester main window](docs/images/main-window.png)

**[⬇ Download for Windows](https://github.com/alirazapu/apitester-desktop/releases/latest)** · [User guide](docs/USER-GUIDE.md) · [What's new](CHANGELOG.md) · [License](LICENSE.txt) · [Report a problem](https://github.com/alirazapu/apitester-desktop/issues)

---

## Download and install

1. Open the **[latest release](https://github.com/alirazapu/apitester-desktop/releases/latest)** and, under **Assets**, download `API-Tester-Setup-<version>.exe`.
2. Run it and follow the steps. It installs for your Windows account only, so **no administrator rights are needed**. It adds a desktop shortcut and a Start-menu entry.
3. If Windows shows **"Windows protected your PC"**, click **More info › Run anyway**. The installer is not code-signed, which is why SmartScreen asks. Only download it from this repository's Releases page.

| | |
|---|---|
| **Requirements** | Windows 10 or 11, 64-bit. About 400 MB of disk space. |
| **Update** | Run the newer installer. Your collections, environments and settings are kept. |
| **Uninstall** | *Settings › Apps › Installed apps › API Tester › Uninstall*. Your data stays in `%APPDATA%\API Tester` until you delete that folder. |

## Features

- **Requests.** Any method, including custom ones. Query and path parameters, headers, cookies. Bodies: JSON, text, XML or HTML, form-data with files, x-www-form-urlencoded, binary files and GraphQL.
- **Responses.** Pretty, raw and preview views with search. Also headers, cookies, test results and a timeline (redirects, TLS, timings). Save a response to a file or as an example.
- **Collections and folders.** Nest folders and add descriptions. Right-click menus cover add, rename, duplicate, copy and paste, move, sort, export and delete. Drag and drop moves requests and folders.
- **Variables and environments.** Globals, environments and collection variables, plus data-file and script variables, resolved with Postman's priority order. `{{variable}}` names are highlighted, with suggestions as you type and their value on hover. There are 119 dynamic variables such as `{{$guid}}`, `{{$timestamp}}` and `{{$randomInt}}`.
- **Authorization.** Inherit from parent, Bearer token, Basic, API key, Digest, OAuth 1.0, OAuth 2.0, AWS Signature v4 and JWT. OAuth 2.0 supports authorization code (with PKCE), implicit, password and client-credentials grants, and token refresh.
- **Scripts and tests.** Pre-request and test scripts in JavaScript, with the Postman-compatible `pm` API. That includes `pm.test`, `pm.expect` (Chai), `pm.environment`, `pm.sendRequest`, JSON Schema checks, lodash, CryptoJS and moment.
- **Collection Runner.** Run a collection or folder with iterations and delays. Feed it data from CSV or JSON files, and control the order with `setNextRequest`. Results can be exported.
- **Import and export.**
  - Import: Postman collections v2.0/v2.1, environments, globals and data dumps; OpenAPI 3.x and Swagger 2.0 (JSON or YAML); HAR files; cURL commands.
  - Export: Postman v2.1 collections and environments, plus a full backup.
- **Code snippets for 13 targets.** cURL (bash and cmd), PowerShell, raw HTTP, JavaScript fetch, Node.js axios, Python requests, PHP cURL and Guzzle, C#, Go, Java and Ruby.
- **WebSocket client.** Saved messages, JSON formatting and a message log.
- **Connections.** HTTP proxy, client certificates (PFX/P12 or PEM), custom CA files or the Windows certificate store, and SSL verification on or off.
- **Everything else.** Cookie manager, console, request history, light and dark themes, and keyboard shortcuts.

## Quick start

**Send a request.** Press **Ctrl+T**, type a URL and press **Ctrl+Enter**. Press **Ctrl+S** to save the request into a collection.

**Use an environment.** Environments hold values such as `base_url` or `token` that change between, for example, your local and staging servers.

![Environments](docs/images/environments.png)

- **Pick one.** Use the dropdown at the top right of the window.
- **Add or edit one.** Use the **✎** button next to the dropdown, or the end of the dropdown list: **＋ New environment…**, **✎ Edit "…"**, **☰ Manage environments** and **🌐 Edit Globals…**. The **Environments** tab in the sidebar lists them all.
- **Add a variable.** Type its name in the empty last row, then press **Save** (Ctrl+S). Set the type to *secret* for passwords and tokens.
- **Use it.** Write `{{base_url}}` anywhere: in URLs, headers, bodies, auth fields and scripts. Green means the variable has a value, red means it doesn't. The **👁** button shows every variable in use and where each value comes from.

**Bring your Postman work.** Click **Import** (Ctrl+O), then choose a file, paste text or a cURL command, or enter a link. Collection variables, folders, auth and scripts come along.

**Run a collection.** Right-click a collection, choose **Run collection**, then click **Run**.

![Collection Runner](docs/images/runner.png)

Each feature is explained in the [User guide](docs/USER-GUIDE.md).

## Keyboard shortcuts

| Keys | Action | Keys | Action |
|---|---|---|---|
| Ctrl+Enter | Send | Ctrl+T | New request tab |
| Ctrl+S | Save | Ctrl+W | Close tab |
| Ctrl+Shift+S | Save as | Ctrl+Tab | Next tab |
| Ctrl+O | Import | Ctrl+L | Focus the URL |
| Ctrl+F | Find in the response | Ctrl+B | Beautify the JSON body |
| Ctrl+Shift+R | Collection Runner | Ctrl+Alt+C | Console |
| Ctrl+\ | Show or hide the sidebar | Ctrl+, | Settings |
| F2 / Del | Rename / delete the selected item | Ctrl+D / C / V | Duplicate / copy / paste |

## Your data and privacy

- **Local only.** Everything is stored as JSON files on your PC in `%APPDATA%\API Tester\data`. *Settings › Data* opens that folder and makes a full backup.
- **Nothing hidden.** No account, sign-in, analytics or update check. The app only connects to the servers you send requests to.
- **Plain-text values.** Saved requests and history may contain tokens and passwords, as in any API client. Mark sensitive variables as *secret* so they are hidden on screen.

## Help and feedback

- **Problems and ideas.** [Open an issue](https://github.com/alirazapu/apitester-desktop/issues). Include the version (*Help › About*) and the steps to reproduce.
- **Security issues.** See [SECURITY.md](SECURITY.md).
- **Source code.** The source code is not public, and the project does not accept code contributions; see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

API Tester is made by Ali Raza ([alirazapu](https://github.com/alirazapu)). It is **free to download, install and use**, at home or at work. You may share the unmodified installer or a link to this page. You may **not** modify the code, reuse it in other projects, redistribute changed versions or sell it. See [LICENSE.txt](LICENSE.txt) for the full terms.

It is built with Electron and other open-source components, which keep their own licenses; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
