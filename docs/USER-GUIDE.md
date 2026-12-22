# API Tester user guide

This guide covers API Tester 2.0.1 for Windows, made by Ali Raza ([alirazapu](https://github.com/alirazapu)). New to the app? Start with the [Quick start](../README.md#quick-start) in the README.

**Contents:** [The window](#the-window) · [Requests](#requests) · [Responses](#responses) · [Collections and folders](#collections-and-folders) · [Variables and environments](#variables-and-environments) · [Authorization](#authorization) · [Scripts and tests](#scripts-and-tests) · [Collection Runner](#collection-runner) · [Import and export](#import-and-export) · [Code snippets](#code-snippets) · [WebSocket](#websocket-requests) · [Cookies, history and console](#cookies-history-and-console) · [Settings](#settings) · [Data and backups](#data-and-backups) · [Troubleshooting](#troubleshooting)

---

## The window

- **Top bar.**
  - **+ New** creates a request, collection or environment. **Import** and **Runner** sit next to it.
  - On the right: the **environment picker** with its **✎** (add or edit) and **👁** (quick look) buttons, then **Cookies**, **Settings** and the **theme** switch.
- **Sidebar.** Three tabs: **Collections**, **Environments** and **History**. Use the filter box to search; **+** adds a collection or environment. Ctrl+\ shows or hides the sidebar.
- **Tabs.** Every request, collection, environment and run opens in a tab. A dot means unsaved changes. Drag tabs to reorder them; right-click a tab for close, save, rename, duplicate and *Reveal in sidebar*.
- **Status bar.** Opens the **Console** (Ctrl+Alt+C) and the list of keyboard **Shortcuts**.

## Requests

1. **Method.** Pick GET, POST, PUT, PATCH, DELETE, HEAD or OPTIONS, or choose *Custom…* for any other.
2. **URL.** Type it, or paste a whole **cURL command** into the URL box to import it. Query parameters stay in step with the **Params** table. Write `:name` in the path (`/users/:id`) to get a **Path variables** table.
3. **Headers.** Add your own. Headers the app adds by itself (User-Agent, Content-Type, cookies and so on) are listed under *auto headers*.
4. **Body.**
   - *none*.
   - *raw*: JSON, text, JavaScript, HTML or XML. JSON is checked as you type, and Ctrl+B beautifies it.
   - *form-data*: text and file fields.
   - *x-www-form-urlencoded*.
   - *binary*: one file.
   - *GraphQL*: query and variables.
5. **Settings tab.** Per-request overrides of SSL verification, redirects, timeout, URL encoding and cookies.
6. **Send.** Press **Ctrl+Enter**. **Save** with **Ctrl+S** (Ctrl+Shift+S for *Save as*); the dialog lets you pick or create a collection and folder.

Any **Bulk Edit** link switches a table to plain `key: value` lines, which is handy for pasting many headers at once.

## Responses

- **Summary.** Status, time and size appear above the response.
- **Body.**
  - *Pretty* shows formatted JSON or XML; *Raw* shows the text as sent; *Preview* renders HTML and images.
  - Ctrl+F searches the body.
  - *Save Response* writes the body to a file, saves it as an **example** of the request, or copies it.
- **Other tabs.**
  - *Cookies*: what the server set.
  - *Headers*.
  - *Test Results*: filter by passed or failed.
  - *Timeline*: redirects, TLS details and timing.
- **Notices.** A notice above the response appears for unresolved `{{variables}}` and for script errors.

## Collections and folders

A **collection** is a set of requests, in folders if you like. Collections and folders also carry **authorization**, **scripts**, **variables** (collections only) and **documentation**, which the requests inside inherit.

**Right-click** anything in the sidebar:

| On | You can |
|---|---|
| Collection | Add request / WebSocket request / folder · Paste · Run · Edit · Variables · Rename · Duplicate · Sort A-Z · Expand / collapse all · Export (Postman v2.1 or API Tester format) · Delete |
| Folder | The same, plus Copy · Move to… · Export as a collection |
| Request | Open · Open as a copy · Send now · Rename · Duplicate · Copy · Paste after · Move to… · Copy URL · Copy as cURL · Generate code · Run from here · Delete |
| Example | Open · Rename · Duplicate · Delete |
| History entry | Open · Send again · Save to a collection · Copy URL / cURL · Delete · Delete the whole day · Clear all |

**Keyboard** (on the selected sidebar item): arrow keys and Enter to move and open, **F2** rename, **Del** delete, **Ctrl+D** duplicate, **Ctrl+C / Ctrl+V** copy and paste.

**Drag and drop:**

- Drop a request or folder **on** a folder to move it inside. Drop it **above or below** an item to place it there. Closed folders open while you hover over them.
- Drag collections to reorder them.
- Drag a request or history entry onto the **tab bar** to open it.
- Drag a history entry over the *Collections* tab, then into a folder, to save it there.

## Variables and environments

Write `{{name}}` anywhere: URL, params, headers, body, auth fields and scripts. While you type `{{`, suggestions appear. Variables are **green** when they have a value and **red** when they don't; hover one to see its value and where it comes from.

**Where values come from**, highest priority first:

1. **Local**: set by a script with `pm.variables.set()`, for one request only.
2. **Data**: the current row of a Collection Runner data file.
3. **Environment**: the one picked at the top right.
4. **Collection variables**: right-click the collection › *Variables*.
5. **Globals**: available everywhere.

### Managing environments

An **environment** is a named set of variables, for example *Local*, *Staging* and *Production*, each with its own `base_url` and `token`.

| To | Do this |
|---|---|
| Use one | Pick it in the dropdown at the top right (*No Environment* turns them off) |
| Create one | **✎ › New environment…**, or the end of the dropdown list, **+ New › Environment** or **+** in the *Environments* sidebar tab |
| Edit the active one | **✎ › Edit "name" (active)**, or **✎ Edit "name"…** at the end of the dropdown |
| Edit any other | **✎** lists every environment; or click it in the *Environments* sidebar tab |
| See them all | **☰ Manage environments** opens the *Environments* sidebar tab |
| Edit Globals | **✎ › Edit Globals**, or *Globals* at the top of the *Environments* tab |
| Rename, duplicate, export, delete | Right-click it in the *Environments* tab, or use the buttons in its editor |

In the editor, **type a new variable's name in the empty last row**, change values in place, and press **Save** (Ctrl+S). Choose the type **secret** for passwords and tokens so they are hidden on screen.

The **👁 quick look** shows every variable the current request can use, which value wins, and links to edit each scope. When no environment is active, it lets you pick one.

**Dynamic variables** produce a new value on every send, such as `{{$guid}}`, `{{$timestamp}}`, `{{$isoTimestamp}}`, `{{$randomInt}}`, `{{$randomEmail}}` and `{{$randomFirstName}}`. Type `{{$` to see all 119.

## Authorization

Set it on a request, folder or collection. **Inherit auth from parent** (the default for requests and folders) uses the nearest folder or collection that sets one.

- **Simple types:** Bearer token, Basic, API key (header or query) and Digest.
- **Signed requests:** OAuth 1.0 (HMAC-SHA1/256/512 or PLAINTEXT), AWS Signature v4 and JWT (HS, RS, PS and ES algorithms).
- **OAuth 2.0:** fill in the grant type and URLs, then click **Get New Access Token**. Supported grants are authorization code (with PKCE), implicit, password and client credentials. **Refresh** renews the token when the server provides a refresh token.

## Scripts and tests

Each request, folder and collection has a **Pre-request** script (runs before sending) and a **Post-response** script (runs after; this is where tests go). They run in order: collection, folders, then request. The script editor has ready-made **snippets**; *Help › Script Reference* lists the whole API.

```js
// Post-response: tests
pm.test("Status is 200", () => pm.response.to.have.status(200));
pm.test("Has an id", () => pm.expect(pm.response.json()).to.have.property("id"));

// Keep a value for the next request
pm.environment.set("order_id", pm.response.json().id);
```

```js
// Pre-request: compute a value
pm.variables.set("now", new Date().toISOString());
```

**Available in scripts:**
- **Variables:** `pm.environment`, `pm.globals`, `pm.collectionVariables`, `pm.variables` and `pm.iterationData`.
- **Request and response:** `pm.request`, `pm.response`, `pm.cookies` and `pm.sendRequest()`.
- **Flow control:** `pm.execution.setNextRequest()` and `skipRequest()`.
- **Tests:** `pm.test` and `pm.expect` (Chai), plus `.to.have.jsonSchema()`.
- **Libraries:** `require()` for lodash, crypto-js, moment, chai, ajv, xml2js, js-yaml, uuid and more.

`console.log()` output appears in the Console.

## Collection Runner

Open it with **Runner** (Ctrl+Shift+R), or right-click a collection or folder and choose **Run**.

**Options:**
- **What to run:** a collection or one folder, with an environment.
- **Iterations and delay** between requests.
- **Data file (CSV or JSON):** each row is one iteration, and its columns are available as `{{column}}` and `pm.iterationData.get("column")`.
- **Variables and storage:** keep the variable values scripts set; save responses; add the requests to History.
- **Stopping:** stop at the first failure.
- **Run order:** tick the requests that should run. They run in collection order; drag them in the sidebar to change it.

Results show every request with its status and tests, filtered by *All*, *Passed* or *Failed*. **Export results** saves them as JSON, and recent runs stay listed.

## Import and export

**Import** (Ctrl+O, or drop a file anywhere in the window) accepts a file, pasted text or a link:

- Postman collections v2.0 and v2.1, environments, globals, and full Postman data dumps.
- OpenAPI 3.x and Swagger 2.0 (JSON or YAML).
- HAR files.
- cURL commands. One command opens in a new tab; several become a collection.
- API Tester backups.

A preview lists what will be imported. Names that already exist get a number added; nothing is overwritten.

**Export:**
- A collection, by right-click › *Export* (Postman v2.1, or API Tester format).
- An environment or Globals (Postman format).
- **Everything**, from *Settings › Data › Export all data (backup)*.

## Code snippets

Click **</>** next to *Save*, or right-click a request › *Generate code*. Variables are filled in. Targets:
- **Command line:** cURL (bash), cURL (Windows cmd), PowerShell and raw HTTP.
- **JavaScript:** fetch, and Node.js axios.
- **Other languages:** Python requests, PHP cURL, PHP Guzzle, C# HttpClient, Go net/http, Java HttpClient and Ruby Net::HTTP.

## WebSocket requests

Choose **+ New › WebSocket Request**, or *WebSocket request* from the **+** tab menu. Enter a `ws://` or `wss://` URL and optional headers, then **Connect**.

- Send text or JSON messages. Save the ones you reuse under *Saved Messages*.
- The log shows sent and received messages with times, and can be searched.

## Cookies, history and console

- **Cookies** (🍪 button). Cookies set by servers are kept and sent back, like a browser does. You can filter them by domain, add or delete them, or clear all. To turn cookies off, use *Settings › General* or a request's *Settings* tab.
- **History** (sidebar tab). Every request sent, grouped by day: open it again, send it again, or save it into a collection. The size limit is in *Settings*.
- **Console** (Ctrl+Alt+C). Shows each request and response, `console.log` output from scripts, warnings and errors.

## Settings

Open with the ⚙ button or Ctrl+, (comma).

| Section | What you can set |
|---|---|
| General | Request and script timeouts, SSL certificate verification, redirects (follow, maximum, keep method, keep Authorization header), automatic URL encoding, cookie jar on/off, User-Agent, maximum response size, history size, whether variable changes made by scripts are saved |
| Certificates | Trust the Windows certificate store (company or local CAs), a custom CA file (PEM), and client certificates per host (PFX/P12 with passphrase, or CRT + KEY) |
| Proxy | Send HTTP and HTTPS requests through an HTTP proxy, with a bypass list |
| Appearance | Theme (light, dark or same as Windows) and font size |
| Data | Open the data folder, export a full backup, import a backup |

## Data and backups

- **Location.** Your data lives in `%APPDATA%\API Tester\data`. Collections are one JSON file each; environments, globals, settings, history, runs and cookies have their own files.
- **Backup.** *Settings › Data › Export all data (backup)* writes everything into one file. *Import a backup* (or the Import dialog) brings it back, for example on another PC.
- **Uninstalling** keeps this folder. Delete it yourself if you want everything gone.

## Troubleshooting

| Problem | What to try |
|---|---|
| "Windows protected your PC" when installing | Click **More info › Run anyway**. The installer is not code-signed. |
| A `{{variable}}` is red / the request goes to `{{base_url}}` | No value in any active scope. Pick the right environment at the top right, or add the variable (**✎** button). The **👁** quick look shows what is defined. |
| SSL / certificate errors | For a company or self-signed CA, enable *Trust the Windows certificate store* or add the CA file in *Settings › Certificates*. For a quick local test, turn off SSL verification for that request (*Settings* tab). |
| `ECONNREFUSED` / `ENOTFOUND` | The server is not running, or the host name is wrong. Behind a company proxy, set it in *Settings › Proxy*. |
| 403 from a site that opens in your browser | Some sites put a bot check (for example Cloudflare's challenge page) in front of the API. Check the response body and headers: the block comes from that check, not from API Tester. |
| Tests or scripts stop with a timeout | Raise *Script timeout* in *Settings › General*. |

Still stuck? [Open an issue](https://github.com/alirazapu/apitester-desktop/issues) with the version (*Help › About*) and the steps to reproduce.
