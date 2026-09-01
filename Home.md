# baileys‐auth — Wiki

Auth state storage adapters for [Baileys](https://github.com/WhiskeySockets/Baileys) (also compatible with `@whiskeysockets/baileys` and `@adiwajshing/baileys`). Provides multiple storage backends — plain JSON files, `sql.js` (pure-JS/WASM SQLite), and `better-sqlite3` (native SQLite) — in both **multi-file** and **single-file** layouts, so you can pick whichever fits your deployment (VPS, Termux, Docker, etc).

- **Package:** `baileys-auth`
- **Author:** FgsiDev
- **License:** MIT
- **Repo:** https://github.com/FgsiDev/baileys-auth
- **Module type:** ESM (`"type": "module"`)

---

## Table of contents

1. [Installation](#installation)
2. [Choosing a backend](#choosing-a-backend)
3. [API reference](#api-reference)
   - [useMultiFileAuthState](#usemultifileauthstate)
   - [useMultiFileSQLJsAuthState](#usemultifilesqljsauthstate)
   - [useMultiFileSQLiteAuthState](#usemultifilesqliteauthstate)
   - [useSingleFileAuthState](#usesinglefileauthstate)
   - [useSingleFileSQLJsAuthState](#usesinglefilesqljsauthstate)
   - [useSingleFileSQLiteAuthState](#usesinglefilesqliteauthstate)
4. [Return shape](#return-shape)
5. [Termux notes](#termux-notes)
6. [Concurrency / locking model](#concurrency--locking-model)
7. [Troubleshooting](#troubleshooting)
8. [Internals](#internals)

---

## Installation

```bash
npm install baileys-auth
# or straight from GitHub
npm i https://github.com/FgsiDev/Baileys-Auth
```

`install.js` runs as a `postinstall` step and acts as a device check:

- **Non-Termux** (regular Linux/VPS/Windows/macOS): installs `better-sqlite3@^12.10.1` automatically, so the `*-sqlite3.js` adapters work out of the box.
- **Termux (Android)**: detected via `process.platform === "android"`, `TERMUX_VERSION`, or `PREFIX` containing `com.termux` — `better-sqlite3` install is skipped automatically, since native builds don't always succeed there. If the postinstall step fails on any platform, install `better-sqlite3` manually yourself.

If `npm install` crashes with `Cannot convert undefined or null to object`, that's a separate known npm bug in the built-in audit step (`@npmcli/metavuln-calculator`), not a `baileys-auth` issue — see [Troubleshooting](#troubleshooting).

Peer requirement: a Baileys package must be installed (`baileys`, `@whiskeysockets/baileys`, or `@adiwajshing/baileys` — any one of the three). `helper.js` auto-detects whichever is present.

---

## Choosing a backend

| Backend | File layout | Engine | Best for |
|---|---|---|---|
| `useMultiFileAuthState` | multi-file (`.json`) | none (plain JSON) | Drop-in replacement for Baileys' default, zero native deps |
| `useMultiFileSQLJsAuthState` | multi-file (`.db`) | sql.js (WASM SQLite) | **Termux (recommended)**, or anywhere native builds are unreliable |
| `useMultiFileSQLiteAuthState` | multi-file (`.db`) | better-sqlite3 (native) | VPS/regular Node — fastest, best for high session-key churn |
| `useSingleFileAuthState` | single `creds.json` | none (plain JSON) | Simple bots, easy to back up/move as one file |
| `useSingleFileSQLJsAuthState` | single `auth.db` | sql.js (WASM SQLite) | **Termux**, single-file preference |
| `useSingleFileSQLiteAuthState` | single `auth.db` | better-sqlite3 (native) | VPS, single-file preference, fastest single-file option |

Rule of thumb:
- **On Termux** → use a `SQLJs` variant (recommended) or plain `use-file`.
- **On a VPS/server** → use a `sqlite3` variant for best performance.
- **Multi-file vs single-file** is purely a layout preference — multi-file isolates each key so a corrupted file only affects one key; single-file is easier to move/back up as one artifact.

---

## API reference

All six exports share the same call signature and return shape unless noted.

```js
const { state, saveCreds /*, close, clearNonCreds */ } = await useXAuthState(folderPath);
```

- `folderPath` — directory where auth data is stored. Created automatically (`mkdir -p` semantics) if it doesn't exist.

### useMultiFileAuthState

Plain JSON, one file per key — the classic Baileys layout. Every key (`creds.json`, `app-state-sync-key-*.json`, `sender-key-*.json`, etc.) is written to its own file inside `folderPath`, with slashes/colons in key names sanitized for the filesystem.

```js
import { useMultiFileAuthState } from "baileys-auth";
import makeWASocket from "baileys";

const { state, saveCreds } = await useMultiFileAuthState("./auth_info");
const sock = makeWASocket({ auth: state });
sock.ev.on("creds.update", saveCreds);
```

Returns: `{ state, saveCreds }`

### useMultiFileSQLJsAuthState

Same multi-file layout as above, but each key is stored as its own sql.js (WASM SQLite) `.db` file instead of raw JSON. No native compilation required — works everywhere, including Termux.

```js
import { useMultiFileSQLJsAuthState } from "baileys-auth";

const { state, saveCreds } = await useMultiFileSQLJsAuthState("./auth_info");
```

Returns: `{ state, saveCreds }`

### useMultiFileSQLiteAuthState

Same multi-file layout, backed by native `better-sqlite3`. Each key gets its own `.db` file with WAL journaling enabled for durability and concurrent-read performance.

```js
import { useMultiFileSQLiteAuthState } from "baileys-auth";

const { state, saveCreds, close } = await useMultiFileSQLiteAuthState("./auth_info");

// call close() on shutdown to release all open SQLite handles
process.on("SIGINT", () => {
  close();
  process.exit(0);
});
```

Returns: `{ state, saveCreds, close }`

### useSingleFileAuthState

Everything (`creds` + all `keys`) in one `creds.json` file inside `folderPath`.

```js
import { useSingleFileAuthState } from "baileys-auth";

const { state, saveCreds, clearNonCreds } = await useSingleFileAuthState("./auth_info");

// wipe all session/sender keys but keep the login creds
await clearNonCreds();
```

Returns: `{ state, saveCreds, clearNonCreds }`

### useSingleFileSQLJsAuthState

Everything in one `auth.db` (sql.js/WASM SQLite) file. Recommended single-file option for Termux.

```js
import { useSingleFileSQLJsAuthState } from "baileys-auth";

const { state, saveCreds, clearNonCreds, close } = await useSingleFileSQLJsAuthState("./auth_info");
```

Returns: `{ state, saveCreds, clearNonCreds, close }`

### useSingleFileSQLiteAuthState

Everything in one `auth.db` (native better-sqlite3, WAL mode) file. Fastest single-file option, best on a regular VPS.

```js
import { useSingleFileSQLiteAuthState } from "baileys-auth";

const { state, saveCreds, clearNonCreds, close } = await useSingleFileSQLiteAuthState("./auth_info");
```

Returns: `{ state, saveCreds, clearNonCreds, close }`

---

## Return shape

Every adapter resolves to (at minimum):

```ts
{
  state: {
    creds: AuthenticationCreds,       // pass directly as `auth: state` to makeWASocket
    keys: {
      get: (type, ids) => Promise<Record<string, any>>,
      set: (data) => Promise<void>,
    },
  },
  saveCreds: () => Promise<void> | void,   // call on sock.ev.on("creds.update", saveCreds)
  clearNonCreds?: () => Promise<void>,     // single-file adapters only — wipes keys, keeps creds
  close?: () => void,                      // SQL-backed adapters only — closes open DB handles
}
```

---

## Termux notes

- The postinstall script (`install.js`) skips installing `better-sqlite3` automatically on Termux, since native module builds frequently fail there.
- **Recommended for Termux:** `useMultiFileSQLJsAuthState` or `useSingleFileSQLJsAuthState` — pure WASM, no native compilation needed.
- If you specifically need the `sqlite3` variants on Termux, you'll need to install `better-sqlite3` and its native toolchain manually — not guaranteed to succeed depending on your Termux/Android setup.
- The plain `use-file` (JSON) variants also work fine on Termux with zero extra dependencies, if you don't need SQL storage at all.

---

## Concurrency / locking model

- All adapters use `async-mutex` to serialize reads/writes **per file path**, preventing corruption from concurrent access to the same key.
- The `*-sqlite3.js` (native) adapters additionally enable SQLite **WAL journaling** (`journal_mode = WAL`, `synchronous = NORMAL`, `busy_timeout = 10000`) for better durability and concurrent-read throughput.
- The multi-file SQLite adapter keeps one open `Database` handle per `.db` file (cached in a map) — call `close()` on shutdown to release them all cleanly.

---

## Troubleshooting

### `npm ERR! Cannot convert undefined or null to object`

This is **not** a `baileys-auth` bug — it's a long-standing npm bug in the built-in `npm audit` step (`@npmcli/metavuln-calculator`), triggered when npm tries to fetch/parse security-advisory data for a package in the tree and the registry response doesn't have the expected shape. It commonly surfaces on installs involving niche/optional packages like `baileys-auth`, `baileys-mbuilder`, etc.

**Fix — skip audit during install:**

```bash
npm i https://github.com/FgsiDev/Baileys-Auth --legacy-peer-deps --no-audit
```

Make it permanent:

```bash
npm config set audit false
```

### `ERESOLVE` / peer dependency warnings (e.g. `jimp` version conflicts)

Baileys 7.x expects `jimp@^1.6.0` as an optional peer; older projects often still have `jimp@0.16.x` installed, which triggers `ERESOLVE` warnings. Use:

```bash
npm i --legacy-peer-deps
```

or update `jimp` in your root project to `^1.6.1` to avoid the conflict entirely.

### `saveCreds is not a function` / auth state not persisting

Make sure you're calling `saveCreds` from the object returned by the `use*AuthState` call, wired to Baileys' `creds.update` event:

```js
sock.ev.on("creds.update", saveCreds);
```

### better-sqlite3 not installed / `sqlite3` adapters throwing on import

Run the postinstall step manually:

```bash
node node_modules/baileys-auth/install.js
```

If that fails on Termux, switch to the `SQLJs` variant instead — no native build required.

---

## Internals

Package layout:

```
baileys-auth/
├── authMulti/
│   ├── use-file.js       # JSON, multi-file
│   ├── use-sqlJs.js      # sql.js (WASM SQLite), multi-file
│   └── use-sqlite3.js    # better-sqlite3 (native), multi-file
├── authSingle/
│   ├── use-file.js       # JSON, single-file
│   ├── use-sqlJs.js      # sql.js (WASM SQLite), single-file
│   └── use-sqlite3.js    # better-sqlite3 (native), single-file
├── helper.js              # resolves whichever Baileys package variant is installed
├── index.js                # re-exports all six adapters
├── install.js               # postinstall: installs better-sqlite3, skipped on Termux
├── package.json
└── package-lock.json
```

- `helper.js` uses `createRequire` to pull `BufferJSON`, `initAuthCreds`, and `proto` from whichever Baileys package is found (`baileys`, `@whiskeysockets/baileys`, or `@adiwajshing/baileys`), so the package works regardless of which Baileys fork/variant a project has installed.
- Key names with `/` or `:` (e.g. `app-state-sync-key`, sender key IDs) are sanitized (`__`, `-`) before being used as filenames, since these characters aren't filesystem-safe on all platforms.

---

## License

MIT — see the [repository](https://github.com/FgsiDev/baileys-auth) for the full license text.
