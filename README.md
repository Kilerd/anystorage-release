# AnyStorage

**One native desktop app for 20 storage backends — with a built-in WebDAV server, local MCP Server, and local HTTP API.**

Built with **Rust**, **Tauri 2**, and **Apache OpenDAL 0.59** for **macOS, Windows, and Linux**.

[Website](https://anystorage.dev) · [Download Latest Release](https://github.com/kilerd/anystorage-release/releases/latest) · [Pricing](https://anystorage.dev/pricing) · [Report an Issue](https://github.com/kilerd/anystorage-release/issues)

> **Note:** This repository hosts public release binaries, changelogs, and issue tracking for AnyStorage.

---

## Why AnyStorage?

Most storage tools force you to choose between an aging GUI transfer client, a driver-heavy mount utility (macFUSE / WinFsp), or a wall of CLI flags.

AnyStorage puts everything in one lightweight native desktop app:

- **20 storage backends in a single tabbed workspace** — protocols, object storage, and cloud drives side by side.
- **Built-in WebDAV Server (`http://127.0.0.1:3211`)** — open all saved connections (buckets, SFTP servers, and cloud drives) as a network drive in Finder or File Explorer without installing macFUSE or WinFsp. Anyone with its username and password can reach all of them.
- **Built-in MCP Server (`http://127.0.0.1:3212/mcp`)** — expose your connected storages to Claude Code, Cursor, VS Code, and Claude Desktop over Streamable HTTP with one-click config snippets.
- **Built-in Local HTTP API (`http://127.0.0.1:3210/api/v1`)** — script against your configured connections with Bearer auth and an OpenAPI spec, plus daily JSONL audit logs for the HTTP API and MCP Server.
- **Per-connection proxy & SFTP host-key verification** — follow the system proxy, use none, or set a custom HTTP, HTTPS, or SOCKS5 proxy for each connection (custom requires Pro; FTP is not supported; SFTP uses a proxy only when it is a custom one). SFTP asks you to confirm a server's identity on first connect and blocks it if the identity changes.
- **Presigned URLs** — generate temporary download/upload links and ready-to-run `curl` commands for all 7 object storage backends. Links last 1 hour by default, up to 24 hours in the app and up to 7 days through MCP or the HTTP API.
- **Local-first architecture** — connections and credentials stay locally on your machine and are never uploaded to AnyStorage servers.

---

## Supported Storage Backends (20)

Powered by Apache OpenDAL 0.59 and a custom `russh`-based SFTP backend:

| Category | Count | Backends |
|---|---:|---|
| **Protocols** | 4 | Local Filesystem, FTP / FTPS, SFTP (password & private key / passphrase), WebDAV |
| **Object Storage** | 7 | Amazon S3 (and S3-compatible), Cloudflare R2, Backblaze B2, Alibaba Cloud OSS, Tencent Cloud COS, Google Cloud Storage (GCS), Azure Blob Storage |
| **Cloud Drives & Services** | 9 | OneDrive (Personal), Google Drive, Dropbox, Koofr, Hugging Face (Models & Datasets), pCloud, Seafile, Yandex Disk, Aliyun Drive *(currently unavailable)* |

---

## Built-in MCP Server Quickstart

Turn every storage connection you already configured in AnyStorage into a local **Model Context Protocol (MCP)** server — no extra CLI daemons or separate credential files.

1. Add your storage backends in AnyStorage. The server connects to them when a tool needs one.
2. Open **Services** in the sidebar and turn on **MCP Server**.
   - Default endpoint: `http://127.0.0.1:3212/mcp` (Streamable HTTP, disabled by default, bound to localhost by default, Bearer token auth).
   - Every tool call is recorded in a daily local JSONL audit log that you can inspect or export in the app.
3. Click a client button in the MCP Server card to copy a ready-to-paste snippet. All but the VS Code one already contain your token:

### Claude Code

```bash
claude mcp add --transport http anystorage http://127.0.0.1:3212/mcp --header "Authorization: Bearer YOUR_TOKEN"
```

### Cursor (`~/.cursor/mcp.json` or project `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "anystorage": {
      "url": "http://127.0.0.1:3212/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`)

Runs `mcp-remote` through `npx`, so Node.js is required:

```json
{
  "mcpServers": {
    "anystorage": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "http://127.0.0.1:3212/mcp",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

Uses VS Code's secret `inputs` prompt so tokens never need to be committed to git:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "anystorage-mcp-token",
      "description": "AnyStorage MCP bearer token",
      "password": true
    }
  ],
  "servers": {
    "anystorage": {
      "type": "http",
      "url": "http://127.0.0.1:3212/mcp",
      "headers": {
        "Authorization": "Bearer ${input:anystorage-mcp-token}"
      }
    }
  }
}
```

### MCP Tools (11 Total)

| Mode | Tools | Description |
|---|---|---|
| **Read-only (5 tools — Free & Pro)** | `list_connections`, `list_directory`, `stat`, `read_text_file`, `get_download_link` | Inspect connections, paginate directories, read file metadata, read UTF-8 text windows (up to 1 MiB), and create presigned download URLs (object storage only). |
| **Full control (6 write tools — Pro)** | `write_text_file`, `create_directory`, `move`, `copy`, `delete`, `get_upload_link` | Write UTF-8 text files (up to 1 MiB), create folders, move or rename within a connection (most object storage does not support this), copy single files within a connection, delete files/directories, and create presigned upload URLs (object storage only). |

> Even on Pro, you can lock the MCP Server (as well as WebDAV and HTTP API) to **Read-only** mode anytime as a safety guardrail. Saved passwords and secret keys are never returned to MCP clients.

---

## Download & Install

| Platform | Minimum Requirement | Installation |
|---|---|---|
| **macOS** (Apple Silicon & Intel) | macOS 11+ | **Homebrew (recommended):**<br>`brew install --cask kilerd/tap/anystorage`<br><br>Or download the `.dmg` from [Releases](https://github.com/kilerd/anystorage-release/releases/latest) or [anystorage.dev](https://anystorage.dev). |
| **Windows** (x64) | Windows 10+ | Download the `.exe` or `.msi` installer from [Releases](https://github.com/kilerd/anystorage-release/releases/latest) or [anystorage.dev](https://anystorage.dev). |
| **Linux** (x64) | Ubuntu 22.04+ (or another distribution with glibc 2.35+) | Download the `.AppImage` or `.deb` package from [Releases](https://github.com/kilerd/anystorage-release/releases/latest) or [anystorage.dev](https://anystorage.dev). |

Interface languages: English, 简体中文, 繁體中文, 日本語.

---

## Free vs Pro

AnyStorage Free is free forever and permits commercial use. Pro unlocks unlimited connections, write capabilities for all three built-in servers, custom proxies, and extended file previews.

| Feature | Free | Pro ($3/mo, $25/yr, or $39 launch one-time until Feb 28, 2027; then $49) |
|---|---|---|
| **Commercial use** | Included | Included |
| **All 20 storage backends** | Included | Included |
| **Saved connections** | Up to 2 | Unlimited |
| **Devices per license** | — | Up to 2 devices |
| **Multi-tab browser, drag-and-drop upload, batch ops, prefix search, transfer queue, presigned URLs** | Included | Included |
| **File preview** | Images | Images, text / code, audio |
| **Proxy for each connection (not FTP)** | Follow system or none | Also custom HTTP, HTTPS, or SOCKS5 |
| **Built-in WebDAV Server (`:3211`)** | Read-only | Read-write (or lock to Read-only) |
| **Built-in MCP Server (`:3212/mcp`)** | 5 read tools | All 11 tools (read + write) |
| **Built-in Local HTTP API (`:3210/api/v1`)** | Read-only | Read-write |
| **Audit logs for the HTTP API and MCP Server (daily JSONL)** | Included | Included |

See full details & 14-day refund policy at [anystorage.dev/pricing](https://anystorage.dev/pricing).

---

## Known Boundaries & Honest Caveats

We would rather tell you upfront than let you hit a surprise after installing:

- **Mounting works via local WebDAV, not FUSE/WinFsp.** This avoids kernel extensions on macOS and driver installs on Windows, at the cost of OS WebDAV limitations (e.g., Windows' built-in WebClient has a 50 MB default limit unless configured or paired with a third-party WebDAV client).
- **No sync, resumable transfers, folder upload or download, or dual-pane mode.** Several files can transfer at once, each in a single stream, with progress, cancel, and history. If you need scheduled sync, `bisync`, or `crypt` overlays, pair AnyStorage with `rclone`.
- **No video or PDF preview.** Supported previews are images (Free) plus text/code and audio (Pro).
- **Local credential storage.** Connection configs are stored locally on your disk (currently as local JSON files, without OS Keychain encryption yet) and never leave your machine to AnyStorage servers.
- **No sign-in button for Google Drive, Dropbox, and OneDrive yet.** You register your own OAuth app with the provider, then enter its client ID and a refresh token in the connection form.
- **Usage ping.** When it starts and then every 6 hours, the app sends `anystorage.dev` your operating system's machine identifier, the license tier, the app version, the platform, and a timestamp. The identifier does not change when you reinstall the app. We use it to count active installs of each version. The heartbeat contains no file names, connection details, or file contents. There is no setting to turn it off yet. Details: [Privacy](https://anystorage.dev/privacy).
- **Plain HTTP on localhost.** Built-in WebDAV, MCP, and HTTP API default to `127.0.0.1` over HTTP without TLS. Optional LAN binding (`0.0.0.0`) shows a warning and asks you to confirm first.

---

## Feedback & Support

- Bug reports & feature requests: [GitHub Issues](https://github.com/kilerd/anystorage-release/issues)
- Email support: `support@anystorage.dev`
- Website: [https://anystorage.dev](https://anystorage.dev)
