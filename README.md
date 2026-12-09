# RustDesk API Server

[![CI](https://github.com/inteliboy/rustdesk-api-server/actions/workflows/ci.yml/badge.svg)](https://github.com/inteliboy/rustdesk-api-server/actions/workflows/ci.yml)
[![Docker](https://github.com/inteliboy/rustdesk-api-server/actions/workflows/docker.yml/badge.svg)](https://github.com/inteliboy/rustdesk-api-server/actions/workflows/docker.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)

A self-hosted **API server and management WebUI for [RustDesk](https://rustdesk.com)**, written in Python
(FastAPI + SQLite). Point your RustDesk clients at it and you get accounts, address books, a device
inventory with online/offline status, groups, tags, sharing, audit logs and remote client management, all
from one small server that runs the same on Windows, Linux, macOS and Docker.

It is an **API / control-plane layer**. It does not replace RustDesk's own `hbbs` (ID/rendezvous) or `hbbr`
(relay) servers, which you keep running alongside it.

```text
RustDesk Client
       |
       +----------------------+
       |                      |
       v                      v
   API Server (this)        hbbs
       |                      |
       |                      v
       |                    hbbr
       |
       v
   WebUI / Management
```

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="screenshots/dashboard-dark.png">
    <img alt="The dashboard: device counts and the server's health" src="screenshots/dashboard-light.png" width="900">
  </picture>
</p>
<p align="center"><sub>The dashboard, in the theme your GitHub is using. More in <a href="#screenshots">Screenshots</a>.</sub></p>

## Highlights

- **Devices**: automatic registration from client heartbeats, online/offline status, search, filters, sorting,
  saved views, bulk actions, per-device timeline, CSV/JSON export and import
- **People**: administrators and users, groups, tags, explicit per-device sharing (view / control),
  personal and shared **address books** in the client's newer per-item protocol
- **Control the clients**: see and **disconnect** incoming connections, push **strategies** (permission
  and behaviour settings) to devices or groups, enroll devices with `rustdesk --assign`
- **Security first**: Argon2id passwords, optional **two-factor** login (also in the RustDesk client),
  **single sign-on** with OpenID Connect, **LDAP / Active Directory** sign-in, a delegable **role permission
  matrix**, account lockout, revocable sessions and API keys, CSRF protection, strict Content-Security-Policy,
  IDOR-safe authorization on every endpoint, protection against device take-over by ID guessing
- **Operations**: SQLite with Alembic migrations, scheduled and pre-upgrade **backups**, **notifications**
  (webhook, ntfy, e-mail), log retention, server CPU/memory charts, Prometheus `/metrics`, `/health` and `/ready`,
  optional network allow-list for the WebUI
- **Self-contained WebUI**: light/dark themes, accent colours, no third-party requests, no Node.js at runtime,
  in English, Polish, French, German and Spanish

See [Features](#features) for the complete list.

## Screenshots

All screenshots are in the [`screenshots/`](screenshots/) folder. The WebUI has light and dark themes (choose
**Appearance** at the top right, or leave it on "system"), so every page is shown in both. Everything on
them is fictional demo data: made-up people, devices and addresses, made-up hardware in the server panel and typical container paths.

| Page | Light | Dark |
| ---- | ----- | ---- |
| Dashboard: counts and what needs a look | [dashboard-light.png](screenshots/dashboard-light.png) | [dashboard-dark.png](screenshots/dashboard-dark.png) |
| Dashboard: server panel (CPU and memory charts, version, commit, whether a newer build exists) | [dashboard-server-light.png](screenshots/dashboard-server-light.png) | [dashboard-server-dark.png](screenshots/dashboard-server-dark.png) |
| Dashboard with the menu on the left (**Appearance > Menu**), and the account controls at the top right | [dashboard-menu-left-light.png](screenshots/dashboard-menu-left-light.png) | [dashboard-menu-left-dark.png](screenshots/dashboard-menu-left-dark.png) |
| Devices: status, owner, group, tags | [devices-light.png](screenshots/devices-light.png) | [devices-dark.png](screenshots/devices-dark.png) |
| Devices waiting for approval (`NEW_DEVICE_POLICY=approve`): approve or reject one or several at once | [devices-pending-light.png](screenshots/devices-pending-light.png) | [devices-pending-dark.png](screenshots/devices-pending-dark.png) |
| Click a device's ID to choose how to connect: the RustDesk client or the browser (when the web client is on) | [devices-connect-menu-light.png](screenshots/devices-connect-menu-light.png) | [devices-connect-menu-dark.png](screenshots/devices-connect-menu-dark.png) |
| A device: details, strategy, sharing | [device-detail-light.png](screenshots/device-detail-light.png) | [device-detail-dark.png](screenshots/device-detail-dark.png) |
| The [web client](#web-client-control-a-device-in-the-browser): the password screen of a session in the browser (it follows the WebUI's theme and accent color) | [webclient-light.png](screenshots/webclient-light.png) | [webclient-dark.png](screenshots/webclient-dark.png) |
| The web client in a session: the stream's numbers in the bar (codec, resolution, FPS, bitrate, latency, decode time), the dock, and the chat window (the remote screen here is a drawn placeholder) | [webclient-session-light.png](screenshots/webclient-session-light.png) | [webclient-session-dark.png](screenshots/webclient-session-dark.png) |
| The web client's Type window: text to write or paste, sent to the remote device as key presses (the remote screen is a drawn placeholder) | [webclient-type-light.png](screenshots/webclient-type-light.png) | [webclient-type-dark.png](screenshots/webclient-type-dark.png) |
| The web client's on-screen keyboard, with Ctrl armed for the next key (the remote screen is a drawn placeholder) | [webclient-keyboard-light.png](screenshots/webclient-keyboard-light.png) | [webclient-keyboard-dark.png](screenshots/webclient-keyboard-dark.png) |
| The web client's file manager: two panes, Send and Receive, the transfer queue | [webclient-files-light.png](screenshots/webclient-files-light.png) | [webclient-files-dark.png](screenshots/webclient-files-dark.png) |
| Logs: Activity (what happened in the WebUI and the API) | [logs-activity-light.png](screenshots/logs-activity-light.png) | [logs-activity-dark.png](screenshots/logs-activity-dark.png) |
| Logs: connections reported by the clients | [logs-light.png](screenshots/logs-light.png) | [logs-dark.png](screenshots/logs-dark.png) |
| Address book | [address-book-light.png](screenshots/address-book-light.png) | [address-book-dark.png](screenshots/address-book-dark.png) |
| Strategies | [strategies-light.png](screenshots/strategies-light.png) | [strategies-dark.png](screenshots/strategies-dark.png) |
| Deploy: config string, QR code, setup commands | [deploy-light.png](screenshots/deploy-light.png) | [deploy-dark.png](screenshots/deploy-dark.png) |
| Deploy: the Windows installer builder, the code signing certificate and the files it keeps | [deploy-installer-light.png](screenshots/deploy-installer-light.png) | [deploy-installer-dark.png](screenshots/deploy-installer-dark.png) |
| Settings: notifications, database backups | [settings-light.png](screenshots/settings-light.png) | [settings-dark.png](screenshots/settings-dark.png) |
| Settings: options set with environment variables, and whether they are on (the top of the list) | [settings-options-light.png](screenshots/settings-options-light.png) | [settings-options-dark.png](screenshots/settings-options-dark.png) |
| Users (administrators) | [users-light.png](screenshots/users-light.png) | [users-dark.png](screenshots/users-dark.png) |
| Security: password, sessions, API keys | [security-light.png](screenshots/security-light.png) | [security-dark.png](screenshots/security-dark.png) |

## Quick start

### Docker

```bash
git clone https://github.com/inteliboy/rustdesk-api-server.git
cd rustdesk-api-server

# one-time: a secret for signing sessions, kept in .env (never commit it)
python3 -c "import secrets; print('SECRET_KEY=' + secrets.token_urlsafe(48))" > .env

docker compose up -d
```

On Windows PowerShell, create `.env` with
`"SECRET_KEY=$(python -c "import secrets; print(secrets.token_urlsafe(48))")" | Set-Content -Encoding ascii .env`.

Open <http://127.0.0.1:21114>, create the administrator on the setup screen, and you are in. The database
lives in a Docker volume and survives `docker compose down` / `up`.

**Prebuilt image.** Every push to `main` publishes a multi-architecture image (amd64, arm64) to the GitHub
Container Registry, so you can skip the clone and the build:

```bash
docker run -d --name rustdesk-api --restart unless-stopped \
  -p 21114:21114 -v rustdesk-data:/app/data \
  -e SECRET_KEY="paste-a-long-random-string" \
  -e EXTERNAL_URL="http://your-server:21114" \
  ghcr.io/inteliboy/rustdesk-api-server:latest
```

Details, upgrades, backups and running the CLI inside the container are under
[Docker](#docker-installation).

### Windows

```powershell
git clone https://github.com/inteliboy/rustdesk-api-server.git
cd rustdesk-api-server

python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e ".[dev]"

python -m rustdesk_api
```

### Linux and macOS

```bash
git clone https://github.com/inteliboy/rustdesk-api-server.git
cd rustdesk-api-server

python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

python -m rustdesk_api
```

Then open <http://127.0.0.1:21114>. Use `pip install .` instead if you only want to run it and do not need
the development tools.

### Connect a RustDesk client

In the RustDesk client's network settings set **ID server**, **Relay server** and **Key** to your `hbbs` /
`hbbr`, and **API server** to `http://your-server:21114` (the `http://` is required). Sign in with an account
created in the WebUI (the username, or the account's e-mail address, in either letter case; the WebUI login
takes both too), and the client's address book, devices and logs start flowing. More in
[RustDesk client configuration](#rustdesk-client-configuration).

## Compatibility with RustDesk clients

Compatibility with real clients matters more here than a tidy API, so the state is tracked openly in
[`docs/rustdesk-compatibility.md`](docs/rustdesk-compatibility.md), including exactly what was and was not
tested. In short:

- **Tested against a real client (RustDesk 1.4.9, Windows):** login, heartbeat, system info, current user,
  and the legacy address book.
- **Implemented from the client's source, not yet exercised live:** the newer per-item address book, audit
  logs (`/api/audit/*`), connection notes, disconnect and strategies (including the server options that move
  clients to other servers), `--assign`, the two-factor login dialog and the OpenID Connect "Continue with ..."
  sign-in (also tested only against an in-process fake provider).
- **Tried briefly:** one Android device (sign-in, heartbeat and system info work; see
  [Android clients](#android-clients)).
- **Not tested:** other client versions and platforms (macOS, Linux, iOS, web client).

Treat it as a young project: run it against a test client first, and please report what you find.

## Contents

[Screenshots](#screenshots) · [Features](#features) · [Requirements](#requirements) · [Installation](#windows-installation) ·
[Docker](#docker-installation) · [Configuration](#configuration) · [Managing clients](#managing-clients) ·
[Two-factor authentication](#two-factor-authentication) · [Single sign-on](#single-sign-on-openid-connect) ·
[LDAP](#ldap--active-directory-sign-in) · [Roles and permissions](#roles-and-permissions) ·
[Accounts and access](#accounts-and-access) ·
[Working with many devices](#working-with-many-devices) · [Device identity](#device-identity) ·
[Monitoring](#monitoring-and-network-access) · [Log retention](#log-retention) ·
[Notifications](#notifications) · [Database backups](#database-backups) ·
[Deploying clients](#deploying-many-clients) · [Windows installer](#windows-installer) · [Web client](#web-client-control-a-device-in-the-browser) · [Default strategy](#default-strategy-and-fleet-hygiene) ·
[Languages](#languages) · [Database](#database) ·
[First-run setup](#first-run-setup) · [Client configuration](#rustdesk-client-configuration) ·
[Older API servers](#moving-clients-from-an-older-api-server) · [Reverse proxy](#reverse-proxy-setup) · [Security](#security-recommendations) ·
[Backup and restore](#backup--restore) · [API docs](#api-documentation) · [Development](#development) ·
[Testing](#testing) · [Troubleshooting](#troubleshooting) · [Contributing](#contributing) ·
[License](#license)

## Status

Version 0.2.0. Phases 1 and 2 of the plan are done (application bootstrap, authentication, the
RustDesk-compatible API, device registration and heartbeat, groups, tags, sharing, admin UI, audit logs),
plus the account, fleet-management and hardening work described below, and OpenID Connect single sign-on from
Phase 3. LDAP sign-in and webhook notifications are not implemented.

## Features

- Python backend (FastAPI), SQLite by default
- RustDesk-compatible API endpoints (`/api/login`, `/api/heartbeat`, `/api/sysinfo`, ...)
- Project management REST API (`/api/v1/...`) with an OpenAPI spec
- A browser web client: control a device from a tab, bridged to hbbs/hbbr (opt-in; [details](#web-client-control-a-device-in-the-browser))
- Argon2id password hashing, revocable/expirable session tokens, CSRF protection for
  cookie-authenticated WebUI requests
- Device registration, heartbeat-based online/offline detection, search, pagination
- Device groups (owned per-user) and a global tag vocabulary, both usable as device filters
- Explicit device sharing (view/control permissions, optional expiry) - IDOR-safe, never
  implicitly grants delete or reassignment rights
- User management with administrator/user roles
- Server status on the administrator's dashboard: CPU and memory of the API server process and of the
  machine as live charts, plus the hardware (processor, RAM, disk) and software (OS, Python,
  library and SQLite versions, database size) it runs on - see Server status below
- Control of the RustDesk clients themselves: see who is connected to a machine and **disconnect** them,
  push **client strategies** (permission and behaviour settings) to devices or whole groups, and
  place devices with `rustdesk --assign` - see Managing clients below
- Optional **two-factor authentication** (authenticator-app codes plus recovery codes) for the WebUI and
  for the RustDesk client's own login - see Two-factor authentication below
- Optional **single sign-on with OpenID Connect** (Keycloak, Authentik, Google, Microsoft Entra, Okta, ...) in
  the WebUI and behind the RustDesk client's "Continue with ..." button - see Single sign-on below
- Optional **LDAP / Active Directory sign-in**: a WebUI password that does not match locally is tried
  against a directory instead - see LDAP below
- A delegable **role permission matrix** (Devices, Users, Groups, Address books, Logs, Policies, Settings,
  Tokens, each None/View/Manage), assignable to a user or a user group, without full administrator access -
  see Roles and permissions below
- Account self-service and hardening: optional **self-registration** (with admin approval),
  administrator-issued **password-reset links**, **account lockout**, a list of your signed-in
  **sessions**, and personal **API keys** for scripts - see Accounts and access below
- Working with a fleet: **bulk actions** on the device list, filters (status, group, tag) with sorting,
  **saved views**, a per-device **timeline**, and CSV/JSON **export and import** - see Working with many
  devices below
- Device identity protection: a stranger who guesses a RustDesk ID cannot take the device over with an
  anonymous upload; a different install has to be approved by the owner - see Device identity below
- Optional restriction of the WebUI and management API to your own networks
  (`WEBUI_ALLOWED_NETWORKS`) and a token-protected Prometheus **`/metrics`** endpoint - see Monitoring
  and network access below
- Audit logging of administrative actions, with who/what shown under **Logs > Activity** (administrators)
- Log retention: activity, connection, file-transfer and alarm logs older than a configurable
  age are deleted automatically (defaults 365 / 180 days, `0` keeps forever), and
  expired login sessions are cleaned up - see Log retention below
- Connection, file-transfer and security-alarm logs reported by RustDesk clients
  (`/api/audit/conn`, `/api/audit/file`, `/api/audit/alarm`), visible per device owner/share - requires the *controlled* client's
  `API Server` to point at this server. File transfers show direction and From -> To (the
  client reports only the path on the controlled device). Only administrators can delete
  entries (one, all, or one device's); each deletion is itself audit-logged
- **Connection notes**: a user who turns on **Ask for note at end of connection** in the RustDesk client
  (Settings, off by default, needs the client signed in to this server) is asked for a note when a session ends;
  it is shown with that connection under Logs and on the device's timeline
- Address books for the RustDesk client: a personal book per user plus **shared books** you can
  share with other users (read-only, read/write or full control), managed from the WebUI or by
  the client itself. Speaks the client's newer per-item address-book protocol (no more
  whole-list overwrites and no "Legacy address book" label), with the legacy protocol kept as
  a fallback - see `ADDRESS_BOOK_LEGACY_MODE` and `docs/rustdesk-compatibility.md`
- Hover a public IP address for WHOIS-style details (network, organization, country, range)
  via RDAP - see the privacy note under Security recommendations
- RustDesk IDs are links that start a connection in your installed client
  (`rustdesk://connect/<id>`); usernames link to the user's details (administrators)
- Server-rendered WebUI (dashboard, devices, groups, tags, users) with light/dark/system themes
  and a selectable accent color (blue by default), chosen per browser under **Appearance**
- The menu can run along the top or down the left side (**Appearance > Menu**, remembered per browser), with an
  icon per page; on the left it narrows to icons only with the button under it. On a narrow screen the top menu is
  used whatever was chosen. The icons are [Remix Icon](https://remixicon.com) (Apache-2.0).
- Fully self-contained WebUI: the stylesheet is compiled ahead of time and served locally, so
  pages load nothing from third-party origins and work on an isolated network
- Strict Content-Security-Policy (`script-src 'self'`): the WebUI runs no inline script, so an
  HTML injection cannot execute JavaScript
- **Notifications** to a webhook, ntfy or e-mail (offline devices, new devices, take-over attempts, client alarms,
  locked accounts, failed backups), **scheduled and pre-upgrade database backups**, a **default strategy** for new
  devices, **archiving** of devices that are gone and a flag for **outdated clients** - see Notifications, Database
  backups and Default strategy and fleet hygiene below
- A **Deploy** page with the client's config string, a QR code and setup commands - see Deploying many clients - and a
  **Windows installer** builder (any RustDesk release incl. nightly, x64/ARM64, optional signing, optional permanent
  password) - see Windows installer
- A **Settings** page that lists every option set with an environment variable and whether it is on or off, with
  secrets reported only as set or not - see Configuration
- WebUI in English, Polish, French, German, Spanish and Simplified Chinese - see Languages below
- Runs natively on Windows/Linux/macOS, or via Docker
- Alembic database migrations

## Requirements

- Python 3.10+
- No Linux-specific dependencies; development happens primarily on Windows

## Windows installation

Follow the [Windows quick start](#windows). The database is created on first start (`data/rustdesk.db`
relative to where you run it, unless `DATABASE_URL` says otherwise) and migrations run automatically.

To upgrade: `git pull`, then `pip install -e ".[dev]"` again and restart. Take a
`rustdesk-api backup` first - a new version may migrate the database.

## Linux installation

Follow the [Linux and macOS quick start](#linux-and-macos). Nothing needs systemd, but a unit file that runs
`python -m rustdesk_api` from the virtual environment is a natural way to keep it running. Upgrade as on
Windows.

## macOS installation

Same as Linux, using the system or Homebrew Python 3.10+.

## Docker installation

```bash
docker compose up -d
```

`docker-compose.yml` builds the image from this repository and needs a `SECRET_KEY` (in your environment or a
`.env` file next to it - see the [quick start](#docker)). Open <http://127.0.0.1:21114>.

- **Data.** The SQLite database is in the named volume `rustdesk-data` (mounted at `/app/data`), so it
  survives `docker compose down` and `up`; `docker compose down -v` deletes it. A named volume is used because
  the container runs as a non-root user (uid 10001) and a bind-mounted `./data` that Docker created as root
  would not be writable on Linux. To use a folder instead, change the volume to `./data:/app/data` and run
  `mkdir -p data && sudo chown 10001:10001 data` first (Docker Desktop on Windows and macOS needs no `chown`).
- **Settings.** Every variable in `.env.example` can be set on the container (`docker run -e NAME=value`). With
  Compose, only the variables `docker-compose.yml` lists are read from your environment or the `.env` file
  (`SECRET_KEY`, `DATA_ENCRYPTION_KEY`, `EXTERNAL_URL`, `SECURE_COOKIES` and the `OIDC_*` ones); add any other,
  such as `TRUSTED_PROXIES`, under `environment:` in that file. Set `EXTERNAL_URL` to the address people type into
  the browser (password reset and sign-in links use it), and `SECURE_COOKIES=true` once it is served over HTTPS.
- **Prebuilt image.** `ghcr.io/inteliboy/rustdesk-api-server`, for amd64 and arm64, tagged `latest`,
  a short commit hash (`sha-1a2b3c4`) and, for releases, the version (`0.2.0`). Use it instead of `build: .`
  by putting `image:` in the compose file. If the repository is private the package is private too: run
  `docker login ghcr.io` with a token that has the `read:packages` scope first.
- **Management commands.** The image's entrypoint is the `rustdesk-api` CLI, so:

  ```bash
  docker compose run --rm rustdesk-api generate-key       # a key for DATA_ENCRYPTION_KEY
  docker compose exec rustdesk-api rustdesk-api create-admin
  docker compose exec rustdesk-api rustdesk-api backup
  docker compose exec rustdesk-api rustdesk-api list-users
  ```

- **Backups.** `rustdesk-api backup` writes a consistent snapshot to `/app/data/backups/` inside the volume.
  Copy it out with `docker compose cp rustdesk-api:/app/data/backups ./backups`. See
  [Backup / restore](#backup--restore).
- **Upgrading.** From source: `git pull && docker compose up -d --build`. Prebuilt image:
  `docker pull ghcr.io/inteliboy/rustdesk-api-server:latest`, then recreate the container. Back up first;
  migrations run when the new container starts.
- **Behind a reverse proxy.** Publish the port only to the proxy, set `TRUSTED_PROXIES` to its address and
  `EXTERNAL_URL` to the public URL. See [Reverse proxy setup](#reverse-proxy-setup).
- **A shell in the container.** The container's main process only writes its log, and it has no terminal
  attached, so the first "Terminal" view in Synology's Container Manager (or `docker attach`) shows log output
  and takes no input. Open a new session instead: in Container Manager choose **Terminal -> Create** and run
  `sh`, or use `docker exec -it rustdesk-api sh`.
- The container has a health check on `/health`, stops cleanly on `SIGTERM` (`docker stop`), and needs no shell.

### How the Docker image is tested

The [Docker workflow](.github/workflows/docker.yml) builds the image on every push and pull request and
checks, against the running container: `/health` and `/ready`, the WebUI and its stylesheet, first-run setup,
a RustDesk-style login, device registration and heartbeat, that it runs as non-root, that the data is still
there after `docker restart` and after `docker compose down` / `up`, that it exits cleanly on `SIGTERM`, and
that neither the secret key nor a password appears in its log. Pushes to `main` and version tags then publish
the image. It does the same as this, which you can run yourself against any disposable container
(`first` on a fresh one, restart it, then `again`):

```bash
python scripts/docker_smoke.py first --url http://127.0.0.1:21114
python scripts/docker_smoke.py again --url http://127.0.0.1:21114
```

That is an automated check, not the same as running it for weeks with real clients: the image has not yet
been exercised that way.

## Configuration

Configuration is via environment variables (or a `.env` file). Copy `.env.example` to `.env`
and adjust as needed:

```powershell
Copy-Item .env.example .env
```

See `.env.example` for the full list of variables (host/port, database URL, secret key,
registration policy, device online timeout, CORS, trusted proxies, RustDesk infrastructure
addresses, session lifetime, rate limiting, log retention, cookie security).

The settings added by client management are `ALLOW_SYSINFO_PRESETS` (see Managing clients) and, for
two-factor authentication and saved address-book passwords, `DATA_ENCRYPTION_KEY`. Accounts and access add
`ALLOW_REGISTRATION`, `REGISTRATION_REQUIRES_APPROVAL`, `PASSWORD_RESET_LIFETIME_MINUTES`,
`LOGIN_LOCKOUT_THRESHOLD`, `LOGIN_LOCKOUT_MINUTES`, `WEBUI_ALLOWED_NETWORKS` and `METRICS_TOKEN`;
device identity adds `DEVICE_UUID_REBIND`, `NEW_DEVICE_POLICY` and `NEW_DEVICE_PENDING_LIMIT`. Each is described in `.env.example`; the `OIDC_*` settings are
explained under [Single sign-on](#single-sign-on-openid-connect). The `NOTIFY_*`, `BACKUP_*`,
`DEVICE_STALE_DAYS` and `MIN_CLIENT_VERSION` settings are explained under [Notifications](#notifications),
[Database backups](#database-backups) and [Default strategy and fleet hygiene](#default-strategy-and-fleet-hygiene).

**Settings** in the WebUI (administrators) has a section *Options set with environment variables*. It lists every
option the server reads, in groups (sign-in and accounts, network and access, devices and clients, data and
backups, notifications, the Windows installer, this server), with the variable names, a one-line explanation,
whether it is **On** or **Off**, and a short fact where there is one (for example "every 24 hours, keeping 7" or
"after 30 days"). Search it by option or variable name, or show only what is on or off. It is read-only: settings
can hold secrets, so they are changed where the server is started, not from a browser. A secret (a key, token,
password, or a URL that carries one) is only reported as set or not, never shown, and the paths and commands
behind the installer options are not shown either. `GET /api/v1/admin/options` returns the same list. When you add a setting to
`config.py`, `pytest` fails until it is listed in `services/options.py`, so the page cannot fall behind.

The Dashboard shows which build is running: the version, the git commit (linked to GitHub) and the RustDesk
client release whose source the protocol code was written against. The Docker images get the commit from CI and
keep it in a file inside the image, so a container that was recreated from saved settings (as Synology's Container
Manager does) still reports the commit of the image it runs, not an old one; from a git checkout it is read from
`git`; otherwise it shows as unknown. `GIT_COMMIT` sets it outside a Docker image, or for your own image built with
`--build-arg GIT_COMMIT=$(git rev-parse HEAD)`. `GET /api/version` returns the same facts.

Generate a real `SECRET_KEY` with:

```powershell
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

## Managing clients

The RustDesk client checks in with this server every few seconds (its *heartbeat*), and the answer can carry
instructions. Three things use that:

**Active connections and disconnect.** A device's page lists the incoming connections the client last reported,
with who is connecting (from the client's own connection log, when it has reported them). The device's owner or
an administrator can **Disconnect** one or all of them. The request reaches the client with its next heartbeat -
a few seconds while a connection is open - so it is not instant. A share with "control" permission can edit the
device but cannot end connections.

**Strategies** (administrators, **Strategies** page). A strategy is a named set of client settings - which
permissions incoming sessions get (keyboard, clipboard, file transfer, ...), how connections are approved, a few
client behaviours. Assign it to a device (its page) or to a group (the Groups page); a device's own strategy wins
over its group's. The client applies it with its next heartbeat. Settings a strategy leaves unset are reset to
the client's default, so removing a setting, or unassigning the strategy, takes effect too. Only the switches
listed on the Strategies page can be pushed - never passwords, IP whitelists or proxy settings. They
are the options the client keeps in its own `Config` store; settings it reads from its local or per-session
config (for example update checks or outgoing-session recording) cannot be reached this way and are not offered.

The **Servers** section (API server, ID server, relay server, key, WebSocket) moves clients to other servers, for
example after a host name change. Those settings are validated strictly (the API server must be a plain `https://`
address, not port 21114, which the client removes) and are *sticky*: they are pushed only while set, and removing
them later leaves clients as they are, because resetting them would erase the addresses and key a client was
installed with. **Try it on one device first** - assign the strategy to that device alone - because a client
that can no longer reach this server cannot be corrected from here. The key must match the ID server's public key.
A worked example is under [Moving clients from an older API server](#moving-clients-from-an-older-api-server).

The **Connection** column on the Devices page (and *API connection* on a device's page) shows whether the
device's last heartbeat came in over **HTTPS** or plain **HTTP** - handy while moving clients off an old
`http://...:21114` address. Behind a reverse proxy it needs the proxy in `TRUSTED_PROXIES` and an
`X-Forwarded-Proto` header (most proxies set it), otherwise every device looks like plain HTTP. If a device's
strategy sets an `https://` API server and its heartbeat arrives over plain HTTP, the client has evidently dropped
that setting (say it was removed by hand), so the strategy is sent again, at most every 5 minutes. That only
works while the client can still reach this server at all; the ID server, relay server and key cannot be checked
this way and are not re-sent.

**`rustdesk --assign`.** Run on a device as administrator/root,
`rustdesk --assign --token <token> --user_name alice --address_book_name "My address book" --address_book_tag office`
puts that device in a user's address book (with tag, alias, note), device group, and - for administrators -
gives it an owner or a strategy (`--strategy_name`). Also `--note` and `--device_name` (sets the alias).
Create the token on the **Security** page (*Enrollment tokens*): it can do this and nothing else, is shown once,
expires (30 days to a year) and can be revoked. A regular login token works as well. A user can only touch
devices that are unowned or theirs and only their own books and groups; anything else needs an administrator.
`--address_book_password` needs a *shared* address book and `DATA_ENCRYPTION_KEY`.

Clients built with `preset-*` options send those in their system-info upload, which carries no credentials.
Honouring them is **off** (`ALLOW_SYSINFO_PRESETS=false`): turning it on lets anyone who can reach this server
place a *new* device in a named user's address book, group or strategy. Only a device's first registration is
ever affected, and each use is audit-logged.

## Two-factor authentication

Turn it on under **Security**: scan the QR code with an authenticator app (any TOTP app; or type the key shown
under it), confirm with a code, and save the ten recovery codes, which are shown once. From then on signing in to the WebUI asks for a code, and so
does the RustDesk client (it shows its own verification-code dialog). Turning it off or making new recovery
codes needs your password and a current code.

- It needs `DATA_ENCRYPTION_KEY`: the secret has to be readable to check codes, so it is stored encrypted with
  that key (`rustdesk-api rotate-data-key` re-encrypts it too). Without the key the Security page says so.
- If the key is later lost, accounts with 2FA **cannot sign in** rather than skipping the second factor; recovery
  codes still work in the WebUI, and an administrator can turn it off for a user (Users page, *Reset 2FA*) or run
  `rustdesk-api disable-2fa --username alice`. Either signs that user out everywhere.
- Codes are accepted a step either side of now and never twice; a sign-in attempt dies after five wrong codes.
  The RustDesk client can only type six digits, so recovery codes are for the WebUI.

## Single sign-on (OpenID Connect)

Let people sign in with your identity provider (Keycloak, Authentik, Google, Microsoft Entra, Okta, ...) in the
WebUI and in the RustDesk client, whose login window then shows a **Continue with ...** button. It is off until
you set both `OIDC_ISSUER` and `OIDC_CLIENT_ID`.

1. At the provider, create a **web / confidential** application (a public client with PKCE also works: leave
   `OIDC_CLIENT_SECRET` empty) and register this redirect URI exactly: `EXTERNAL_URL` + `/api/oidc/callback`, for
   example `https://rustdesk.example.com/api/oidc/callback`. It has to be `https`, except for `localhost`.
2. Set `EXTERNAL_URL` to the address users open, a real `SECRET_KEY` (the sign-in's PKCE verifier and nonce are
   derived from it), and:

   ```env
   OIDC_ISSUER=https://keycloak.example.com/realms/main
   OIDC_CLIENT_ID=rustdesk
   OIDC_CLIENT_SECRET=...
   OIDC_NAME=keycloak
   ```

   The issuer is the address whose `/.well-known/openid-configuration` describes the provider: Keycloak
   `https://HOST/realms/REALM`, Authentik `https://HOST/application/o/SLUG/`, Google `https://accounts.google.com`,
   Microsoft Entra `https://login.microsoftonline.com/TENANT-ID/v2.0` (a single tenant; the multi-tenant `common`
   issuer is not supported). `OIDC_NAME` is the button label; `google`, `github`, `gitlab` and `azure` also get the
   client's own icon. The provider has to put `email` (and `email_verified`) in the ID token: this server never
   calls the user-info endpoint.
3. **Who a provider account is.** Nothing is guessed:
   - A user **links** their account under **Security > Single sign-on** (they sign in as usual, go to the
     provider and come back). From then on the provider account, identified by its issuer and subject and not by
     its e-mail address, signs in as that user.
   - `OIDC_LINK_BY_EMAIL=true` also links, on first sign-in, the local user with the same **verified** e-mail
     address. Leave it off unless you trust the provider: anyone who controls that address there would get that
     account.
   - `OIDC_AUTO_CREATE_USERS=true` creates a plain (never administrator) user for a verified address, and needs
     `OIDC_ALLOWED_EMAIL_DOMAINS` (`example.com,example.org`), which also limits e-mail linking. Such a user has no
     password until an administrator sends a reset link, and cannot unlink their last way in.
   - Otherwise the sign-in is refused and nothing is created. A disabled user cannot sign in either way.
4. In the RustDesk client, sign in as usual under **Settings > Account**; **Continue with ...** opens the
   provider in the browser and the client signs in when you finish there.

Good to know: the provider does the authentication, including any multi-factor step, so a linked account does not
also get the local two-factor prompt. Every sign-in and link is in the audit log (`via` shows `webui_oidc` or
`rustdesk_client_oidc`; failures carry a short reason, never a token). The flow is the authorization code with
PKCE, `state` and `nonce`; ID tokens are checked (signature against the provider's keys with asymmetric
algorithms only, issuer, audience, expiry, nonce) and every provider URL must be https. Not yet tried against a
real provider or a real RustDesk client: see `docs/rustdesk-compatibility.md`.

## LDAP / Active Directory sign-in

Let a WebUI password that does not match a local one be tried against a directory instead - no separate
button, it happens transparently on the same sign-in form. It is off until `LDAP_ENABLED=true` and both
`LDAP_SERVER_URL`/`LDAP_BASE_DN` are set.

```env
LDAP_ENABLED=true
LDAP_SERVER_URL=ldaps://dc1.example.com
LDAP_BASE_DN=dc=example,dc=com
LDAP_BIND_DN=cn=svc-rustdesk,ou=service-accounts,dc=example,dc=com
LDAP_BIND_PASSWORD=...
LDAP_USER_SEARCH_FILTER=(sAMAccountName={username})
LDAP_USERNAME_ATTRIBUTE=sAMAccountName
```

Use `ldaps://` (or `LDAP_USE_STARTTLS=true` with `ldap://`) so the bind password and the directory's answers
are not sent in the clear. `LDAP_BIND_DN`/`LDAP_BIND_PASSWORD` are a service account used only to search for
the signing-in user's DN; that DN is then bound again with the password the person typed, which is the only
real proof of it. The defaults (`LDAP_USER_SEARCH_FILTER=(uid={username})`, `LDAP_USERNAME_ATTRIBUTE=uid`,
`LDAP_EMAIL_ATTRIBUTE=mail`, `LDAP_DISPLAY_NAME_ATTRIBUTE=displayName`) suit a generic LDAP directory; an
Active Directory server usually wants `sAMAccountName` for both, as above.

**Who a directory account is**, in this order and nothing else:

1. A username already linked to a local user (made the first time that username signs in successfully).
2. `LDAP_LINK_BY_EMAIL=true` also links, on first sign-in, the local user with the same e-mail address.
3. `LDAP_AUTO_CREATE_USERS=true` creates a plain (never administrator, unless the group mapping below says
   otherwise) user. Such a user has no local password until an administrator sends a reset link.

Otherwise the sign-in is refused, same as a wrong local password - it never reveals whether the directory
was even reached. `LDAP_ADMIN_GROUP_DN`, if set, is checked on every sign-in: a member of that group DN
(`memberOf` on the directory entry) becomes an administrator, and loses it again the moment they are removed
from the group. This server only ever authenticates against the directory; assigning roles or user groups
(see the next section) to an LDAP-provisioned account is done by hand afterwards, the same as for any other
account. A local account that is disabled or locked out stays that way regardless of what the directory says.
Not yet tried against a real Active Directory or OpenLDAP server - see `docs/rustdesk-compatibility.md`.

## Roles and permissions

Beyond administrator/plain user, a **role** grants someone partial access to the console (Devices, Users,
Groups, Address books, Logs, Policies, Settings, Tokens), each set to **None**, **View** or **Manage**, on the
admin-only **Roles** page. A role never changes which *devices* someone can see - that is still ownership and
device sharing, untouched by any of this - it only changes what they may *do* once they can already reach a
screen. Deleting logs, and the console's own audit trail, sit behind **Manage** of Logs, not **View**.

Assign a role directly to a user (on the Users page) or to a **user group** (its own concept, for assigning a
role to several people at once - not the device-grouping **Groups** page). A user's effective access is the
highest level, per area, across their direct role and every user group they belong to. A role can also
**require two-factor authentication** of everyone who holds it, directly or through a group: an account that
matches but has not turned 2FA on yet can only reach the two-factor setup screen (and sign out) until it does.

Creating or editing roles and user groups, and granting administrator status or assigning a role to a user,
stays administrator-only even for someone with `users: Manage` - a delegate who could hand out roles could
grant themselves anything through the matrix they manage.

## Accounts and access

**Self-registration.** With `ALLOW_REGISTRATION=true` the sign-in page offers *Create an account*
(`/register`). The account is never an administrator, and with the default
`REGISTRATION_REQUIRES_APPROVAL=true` it cannot sign in until an administrator enables it on the Users page
(the activity feed shows who registered). Registration is refused until the first administrator exists (use
`/setup`), and shares the sign-in rate limit. Turning approval off lets anyone who can reach the server create a
working account: only do that on a private network.

**Forgotten passwords.** Nothing is emailed. On the Users page an administrator chooses *Reset link* for the
user and hands the link over (a chat message, in person). The link works once, expires after
`PASSWORD_RESET_LIFETIME_MINUTES` (60 by default), voids any older link for that user, and its secret sits after
the `#` so it never reaches server logs. Setting the password through it signs the user out everywhere and lifts
a lockout; two-factor stays on. The link is built from `EXTERNAL_URL`, so set that to the address users open.
`rustdesk-api reset-password` and the Users page's direct reset still exist.

**Lockout.** `LOGIN_LOCKOUT_THRESHOLD` (10) wrong passwords in a row lock the account for
`LOGIN_LOCKOUT_MINUTES` (15); while it is locked even the right password is refused, or the lock would not stop
guessing. Wrong two-factor codes count too, on both sign-in paths (WebUI and RustDesk client). The first wrong
guess after a lock lapses locks it again. An administrator unlocks on the Users page (a *Locked* badge shows) or
with `rustdesk-api unlock-user --username alice`; a successful login resets the count. Be aware that anyone can
lock a username they know: the per-IP sign-in rate limit keeps that slow, and `0` turns lockout off.

**Changing your password.** **Security -> Password** takes your current password and a new one (8+ characters).
This session stays signed in; every other session, API key and enrollment token of yours ends, so a change
after a suspected leak also cuts off whoever had them. A wrong current password counts towards the lockout
below, like a wrong password at sign-in. It is not available to API keys.

**Sessions.** **Security -> Signed-in sessions** lists your browsers and RustDesk clients with address and
last use. Sign out one, or *everywhere else*.

**API keys.** **Security -> API keys** creates a bearer token for a script that calls this server's `/api/v1`
API (`curl -H "Authorization: Bearer <key>" http://server:21114/api/v1/devices`). A *read* key can only `GET`;
a *full* key acts as you, so treat it like a password (an administrator's full key can do anything an
administrator can). Keys expire (30 days to a year), can be revoked, and are shown once - only a hash is
stored. A key works only as an `Authorization` header on `/api/v1`, never as a cookie and never on the RustDesk
client endpoints, and it cannot manage the account itself (create keys, list sessions, change two-factor).
Keys stop working the moment their user is disabled.

## Working with many devices

- **Bulk actions.** Tick devices on the Devices page and apply *add/remove tag*, *move to group*, and - for
  administrators - *set owner* or *set strategy*, or *delete*. Every device is checked with the same rules as
  editing it alone, and the answer says which were skipped and why (a device you cannot see is reported as not
  found, so this never confirms that an id exists). Up to 200 per request; each change is audit-logged per device.
- **Filters and sorting.** By status (online/offline), group, tag and search text, sorted by last seen,
  registration date, name or ID. All of it happens on the server.
- **Saved views.** *Save these filters* names the current filters; pick it later from *Saved views*. They are
  per user.
- **Timeline.** A device's page shows what happened to it: it came back online (and how long it had been
  silent), connections to it, edits, shares, strategy changes, disconnect requests and takeover attempts. The
  owner and administrators also see who made each change; someone the device is only shared with does not.
  Timeline events age out with the audit log (`AUDIT_LOG_RETENTION_DAYS`).
- **Export.** *Export CSV/JSON* on the Devices page (the devices you may see), *Export CSV* on the Users page,
  and the last 30 days of the audit log under Logs > Activity (administrators). Exports never contain password
  hashes, tokens or device identities, and cells that a spreadsheet would run as a formula are prefixed with a
  quote. Each export is itself audit-logged. The same data is at `/api/v1/export/devices|users|audit`.
- **Import** (administrators, Devices page). A CSV with a header row (or a JSON list) using any of
  `rustdesk_id` (required), `alias`, `name`, `note`, `owner` (username), `group` (an existing group's name),
  `tags` (`;`-separated, created if missing). Existing devices are updated, unknown IDs are created (they take
  their identity from the first real upload). An empty cell leaves the field alone. Every row is checked first;
  *Check only* reports what would happen, and if any row is bad nothing is imported. It moves management data, not
  device secrets, and it does not read other servers' database formats.

## Device identity

The client's `/api/sysinfo` and `/api/heartbeat` carry no credentials by protocol design, and a RustDesk ID is a
9-digit number. The `uuid` the client generates is therefore the only thing tying a heartbeat - and with it the
strategy pushed to the device and the disconnect requests - to a device record.

Without protection, anyone who knew an ID could upload system info with a new uuid and take over the record. So
with the default `DEVICE_UUID_REBIND=approve`:

- an upload for a known ID with a **different** uuid changes nothing; the new uuid is parked, the device gets a
  *Review* badge and a banner, the audit log records an attempt, and the device's owner or an administrator
  **accepts** it (you reinstalled or replaced the machine) or **rejects** it;
- heartbeats from an unknown uuid get no strategy or disconnect handling and no longer make the device look online;
- an upload or RustDesk-client login made **while signed in** as the device's owner (or an administrator) is
  trusted and re-binds at once, so signing in from a reinstalled client just works; a login by another user
  cannot take over an unowned or someone else's device;
- the API no longer returns a device's uuid to anyone.

`deny` ignores such uploads instead; `allow` restores the old behaviour. A brand-new ID always registers freely.
The residual risk is the first upload for an ID nobody has registered yet: whoever sends it first owns the
identity. Import or `rustdesk --assign` a device beforehand if that matters.

## Approving new devices

By default a device this server has never heard of registers itself: the client's `/api/sysinfo` upload carries no
credentials, so anything that can reach the server becomes a device and gets its policy. To require a decision,
set `NEW_DEVICE_POLICY=approve` (default `allow`):

- an unknown ID is recorded as **pending**: the host name, OS, client version and address it reported are kept so you
  can recognise it, and it appears under **Devices → Waiting for approval** (with a banner above the list, a note on
  the Dashboard, a `new_device` notification and an audit entry). It is **not** counted as a device;
- until it is approved it gets no strategy, no disconnect handling and no say in the connection and file-transfer
  logs, its `preset-*` options are ignored, and nobody, an administrator included, can open it in the browser. Its
  heartbeats still update *last seen*, so you can tell it is alive;
- an administrator **approves** it (from the row, the device page or the bulk bar) and it becomes an ordinary
  device from its next heartbeat; or **rejects** it. A rejected device stays on record (so it is not simply
  created again by its next upload) with everything it sends ignored; you can still approve it later, or delete it;
- a device an **administrator brings in** needs no approval: a sysinfo upload or a client sign-in that carries an
  administrator's login, or `rustdesk --assign` with an administrator's token, approves it (and approves a pending one
  it belongs to). A device registered through an ordinary user's login still waits, and is not visible to that user
  until approved. Signing in to the *account* always works; only the device is held back;
- devices that exist when you turn this on stay approved. At most `NEW_DEVICE_PENDING_LIMIT` (500) devices wait at once;
  further unknown IDs are not recorded, so a flood of fake IDs cannot fill the database. With `DEVICE_STALE_DAYS` set,
  a waiting device that has been silent that long is forgotten.

This gates what **this server** does. RustDesk clients also talk to `hbbs`/`hbbr`, which this project does not
control: an unapproved machine can still be reached by its ID and password, and can still use your relay. To keep
strangers off those, run `hbbs` with its `-k` option so that only clients holding your key may register (and set the
key on your clients, see *RustDesk client configuration*).

## Monitoring and network access

- **`/metrics`** (Prometheus text format) is off until `METRICS_TOKEN` is set (16+ characters); scrape it with
  `Authorization: Bearer <token>`. It reports device counts (online/offline/pending review), open connections,
  users (active, locked), active sessions by kind, sign-ins in the last 24 hours by result, and per-process
  heartbeat and system-info counters (these restart from zero and, with several worker processes, are per
  process). It contains counts only - no device data, names or secrets. Not part of the OpenAPI docs.
- **`WEBUI_ALLOWED_NETWORKS`** (comma-separated CIDRs/addresses) limits the WebUI pages, `/api/v1` (including the
  live-update WebSocket) and `/docs` to those networks; anything else gets `403`. The RustDesk client protocol,
  `/health`, `/ready` and `/metrics` are never restricted - clients and monitoring connect from anywhere. An
  address that cannot be determined is refused. Behind a reverse proxy list it in `TRUSTED_PROXIES`, or the
  proxy's own address is what gets checked. `rustdesk-api check-config` prints the effective rule. Mind that this
  can lock you out of the WebUI if the list is wrong; the CLI (`rustdesk-api ...`) still works.

## Server status

Administrators see a **Server** section at the bottom of the Dashboard:

- live cards and charts for CPU (the API server process and the whole machine, as a share of all
  cores) and memory (the process's resident memory, and system memory in use);
- what it runs on: processor, cores, clock, RAM, swap, free space on the disk holding the data,
  operating system, host name, whether it is inside a container, uptime;
- software: application, Python, SQLite and key library versions, database and write-ahead-log size.

Readings are taken every `SERVER_METRICS_INTERVAL_SECONDS` (10, allowed 5-300) and the last
`SERVER_METRICS_HISTORY_MINUTES` (60, allowed 5-360) are kept **in memory**: nothing is written to
the database, the charts start empty after a restart, and with several worker processes each one
reports its own. Inside a container the hardware shown is the host's. The endpoint behind it,
`GET /api/v1/admin/server`, is administrator-only and never returns environment variables,
the database URL or file paths. CPU and memory are read with [psutil](https://pypi.org/project/psutil/),
which has wheels for Windows, Linux and macOS.

## Log retention

Without a limit the activity log (logins, admin changes), the connection log, the
file-transfer log and the alarm log grow forever - and the last three are fed by unauthenticated
client endpoints.
A background task inside the server deletes what has aged out, once at startup and then every
`LOG_RETENTION_INTERVAL_HOURS` (24):

| Setting | Default | Applies to |
| --- | --- | --- |
| `AUDIT_LOG_RETENTION_DAYS` | `365` | the activity log shown under *Logs > Activity* |
| `CONNECTION_LOG_RETENTION_DAYS` | `180` | connection, file-transfer **and** alarm logs |
| `LOG_RETENTION_INTERVAL_HOURS` | `24` | how often the task runs |

`0` keeps that kind of log forever. **The defaults delete data**: after upgrading, anything older
than these limits is removed on the first start, so set the values you want (or `0`) before
starting a server whose history you care about, and take a `rustdesk-api backup` first if unsure.
Deletion happens in batches so it does not stall the server, and a run that deletes any log adds
one activity-log entry ("Retention policy removed ...") with the counts, so removal is itself
traceable. Expired or long-revoked login sessions are cleaned up on the same schedule
regardless of these settings.

To see or run it by hand:

```powershell
rustdesk-api purge-logs --dry-run   # report what would be deleted
rustdesk-api purge-logs             # delete it now
```

Several server processes running the task at once is harmless (every run is idempotent).

## Notifications

The server can tell you when something needs attention, through any of three channels. All of them are
set with environment variables (a webhook URL, an ntfy topic and an SMTP password are credentials, so they
never go into the database and the WebUI shows only the host name): `NOTIFY_WEBHOOK_URL` (a JSON `POST`;
`NOTIFY_WEBHOOK_SECRET` signs the body with HMAC-SHA256 in `X-RustDesk-API-Signature`, and the body also has
`text` and `content` fields so Slack, Mattermost and Discord accept it as it is), `NOTIFY_NTFY_URL` with an
optional `NOTIFY_NTFY_TOKEN` (phone notifications through [ntfy](https://ntfy.sh)), and `NOTIFY_SMTP_HOST`,
`NOTIFY_SMTP_PORT`, `NOTIFY_SMTP_USER`, `NOTIFY_SMTP_PASSWORD`, `NOTIFY_SMTP_SECURITY` (`starttls`, `ssl` or
`none`), `NOTIFY_EMAIL_FROM` and `NOTIFY_EMAIL_TO` (e-mail). Every channel that is set gets every enabled event.

`NOTIFY_EVENTS` chooses the events (default: all but `device_back_online`): `device_offline`,
`device_back_online`, `new_device`, `device_takeover_attempt`, `client_alarm`, `account_locked` and
`backup_failed`. A device is reported offline only if an administrator flagged it (**Notify me when this device
goes offline** on its page, or the bulk action on the device list, so a laptop that sleeps does not page
you), after `NOTIFY_OFFLINE_AFTER_MINUTES` (default 10) without a heartbeat, once per outage. The same alarm from
the same device, and the same locked account, are sent at most once every five minutes, and
`NOTIFY_MAX_PER_MINUTE` (default 20) caps the rest; the next message says how many were dropped.

Sending happens in a background thread, so a dead channel never slows a heartbeat or a login. A redirect from
the webhook or ntfy URL is not followed (it could carry a token to another host), and a failure is reported
without the URL or any credential. **Settings** in the WebUI shows which channels are set and sends a test
message; nothing here has been tried against a real Slack, ntfy or mail server, only against fakes in the tests.

## Database backups

The server backs up its SQLite database by itself, with the same `VACUUM INTO` snapshot as `rustdesk-api backup`:

- **Before a migration.** When a newer version finds the database behind (an upgrade that changes the schema) it
  first writes `rustdesk-premigrate-<time>.db` and only then migrates, so a bad upgrade can be undone. If the copy
  cannot be written the migration does not run (`BACKUP_BEFORE_MIGRATION=false` skips this). The newest five are kept.
- **On a schedule.** Every `BACKUP_INTERVAL_HOURS` (default 24; `0` turns it off) a `rustdesk-auto-<time>.db`, of
  which the newest `BACKUP_KEEP` (default 7) are kept. A restart does not add one; a failed one raises `backup_failed`.
- **By hand.** `rustdesk-api backup`, or **Back up now** under **Settings**; these are never deleted automatically.

They go to `BACKUP_DIR` (default: a `backups` folder next to the database, which in Docker is inside the data
volume). A backup is a full copy of the database with the password hashes in it: keep the folder as private as the
database. Restore by stopping the server, replacing `rustdesk.db` with the backup and starting it again.

## Deploying many clients

**Deploy** in the WebUI (any signed-in user) shows what a RustDesk client needs to know about this server: the
ID server, relay, API server and the public key, as a **config string**, a **QR code**, a **file name** for a
renamed Windows executable and ready-to-run commands (`rustdesk --config ...`, optionally `--assign`). The fields
start from `RUSTDESK_ID_SERVER`, `RUSTDESK_RELAY_SERVER`, `RUSTDESK_KEY` and `EXTERNAL_URL` and can be edited on the
page. It warns about the two mistakes that silently break a client (`https://...:21114` and an API address with no
`http://`). No enrollment token is ever shown there; it is a placeholder, created on **Security**.

The formats come from the client's source (`ServerConfig` in `common.dart`, `custom_server.rs`): the string is
`{"host","relay","api","key"}` as URL-safe base64, reversed. `--config` needs the installed client and administrator
or root rights. This was checked against the source and the string's round trip in the tests, **not** by running a
client against the generated commands: try them on one machine first (the macOS one is the least certain).

## Windows installer

Administrators also get a **Windows installer** card on **Deploy**: pick a RustDesk release - the latest stable, an
older one or the **nightly** build - and an architecture (**x64** or **ARM64**; older releases only have x64), and
the server makes a setup `.exe`. Run on a computer (as administrator) it removes an installed RustDesk, installs
RustDesk's own MSI silently, applies this server's settings with `rustdesk.exe --config <string>` and installs the
service. It is the recipe of a hand-made NSIS script, generated for you:

- **Build on the server** downloads the MSI from the RustDesk releases on GitHub (checked against the SHA-256 GitHub
  publishes for it), writes the NSIS script and runs `makensis`. It needs NSIS on the server - **the Docker image has
  it**; on Windows install it (`winget install NSIS.NSIS`), on Linux `apt install nsis` - and outbound HTTPS to
  `github.com`. The build runs in the background (a download and a build outlast a reverse proxy's patience); one at a
  time; the file is offered for an hour and the last six MSI downloads are cached under `installers/` next to the
  database (`INSTALLER_DIR`).
- **Download build kit (.zip)** gives you `rustdesk.nsi`, `build.ps1` and a README instead, to build the same file on
  **any Windows computer that has NSIS**: it downloads the MSI, builds, and signs if you pass
  `-Thumbprint <certificate in the store>` or `-PfxFile <file>` (`signtool` from the Windows SDK). Use this when the
  code-signing certificate lives on another machine (or a hardware token) rather than on the server.
- **Signing with an uploaded certificate.** Under *Code signing certificate* on the card an administrator uploads a
  `.pfx` / `.p12` file with its password. The server opens it once and checks that it holds a certificate with its
  private key, that it is valid now and, if it states a purpose, meant for code signing. It then stores it **encrypted
  with `DATA_ENCRYPTION_KEY`** - which has to be set: without it nothing is stored, so the private key never lands on
  disk in the clear. The password you typed is not kept either: the key is re-packed under a random password of the
  server's own. The certificate is write-only: the card shows who it was issued to and by, its SHA-1 thumbprint, its
  expiry and who uploaded it, but the file, the key and the password can never be downloaded or shown; you can replace
  or remove it. Every build then signs with it (a box lets you leave it out for one build) in an extra *Signing* step.
  Signing uses `osslsigncode` - **the Docker image has it**; elsewhere install it or set `INSTALLER_OSSLSIGNCODE`. The
  key is handed to it through a private temporary folder that is deleted straight after, with the password in a file
  (`-readpass`), never on the command line. The signature is timestamped by `INSTALLER_TIMESTAMP_URL` (DigiCert by
  default; empty = no timestamp and no outbound request), which keeps it valid after the certificate expires. If
  signing fails the build fails and no unsigned file is left behind; if the certificate cannot be used at all (expired,
  no `osslsigncode`, no data key) the build is made unsigned and says so, unless a client asked for signing explicitly
  (`"sign": true` in the API), which refuses the build. `INSTALLER_SIGN_COMMAND`, below, takes precedence if both are
  set. **Every administrator can then build installers signed with your certificate** - that is the point, but decide
  whether it is acceptable; if not, sign on the computer that holds the certificate with the build kit. Uploading,
  removing and every signed build are in the audit log (with the thumbprint, never a secret), and
  `rustdesk-api rotate-data-key` re-encrypts the stored certificate. It is kept in `installers/signing/`, next to the
  installers and not in the database, so database backups do not contain it and "delete all installers" does not
  remove it.
- **Signing on the server** is optional: set `INSTALLER_SIGN_COMMAND` to the command NSIS should run on the finished
  file, with `%1` where the file goes, for example
  `signtool sign /sha1 <THUMBPRINT> /fd SHA256 /tr http://timestamp.digicert.com /td SHA256 "%1"` (a certificate in
  the server's Windows store, no password involved) or an `osslsigncode` command on Linux. Keep passwords out of it: it
  is written into a temporary script and can appear in process listings. It is never shown in the WebUI, and any
  output that could echo it is scrubbed before it is kept. A failing command fails the build.
- **Where the files are, and removing them.** The downloaded MSIs (`msi/`) and the built setup files (`out/`) live
  in `installers/` next to the database (`INSTALLER_DIR`; `/app/data/installers` in Docker). The card lists them
  (**Files on the server**): download an installer again, delete one file, or delete all MSIs / all installers.
  Deleting is safe - both are made again on demand - and is refused while a build runs. A built installer is also
  deleted automatically an hour after it was made, the next time a build starts. The build kit is made on the fly and
  stored nowhere.
- **Existing settings.** The installer removes an installed RustDesk first (so the version chosen here is the version
  installed). The client's configuration - and so its **ID** - is only deleted if you tick *Also remove RustDesk's
  existing settings*.
- **Permanent password (optional).** Type one in, or click *Generate*, and the finished setup file also runs
  `rustdesk.exe --password <it>` once the service is installed - the same local command the client's own
  "change password" screen uses. This is a *local*, install-time action, not something pushed to already-deployed
  devices later: RustDesk has no server-to-client channel for that (see [Roles and permissions](#roles-and-permissions)
  and the strategy option list below, which deliberately never carry a password, for the same reason - only the
  machine itself should ever be able to set what is needed to connect to it). The password has to end up in the file
  that sets it, so it is in **plain text** inside the generated `rustdesk.nsi` - the build kit's zip carries it too if
  you set one there, and its README says so instead of "it contains no password". It is redacted from build output
  and the audit log either way, and never stored on the server beyond the build's own scratch directory.

Except for that optional password, the file contains only the ID server, relay, API server and the public key - the
same values as the config string. Only administrators can build it (it runs a program and may sign with your
certificate); the audit log records who built one, which release and whether it was signed (never the password
itself). Settings: `INSTALLER_BUILD_ENABLED`,
`INSTALLER_MAKENSIS`, `INSTALLER_DIR`, `INSTALLER_SIGN_COMMAND`, `INSTALLER_OSSLSIGNCODE`, `INSTALLER_TIMESTAMP_URL` and
`INSTALLER_ICON` (default: RustDesk's own icon, fetched from GitHub) - see `.env.example`.

**What has been verified:** builds of a stable and of a nightly release, x64 and ARM64, with the real MSIs and the real
NSIS on Windows (and the signing hook running), the build kit's `build.ps1` under Windows PowerShell 5.1 including
signing with a throwaway certificate, an NSIS-built installer signed with a throwaway uploaded certificate by the real
`osslsigncode` 2.14 (the signature is there and its digest matches the file), and the API, the script generation and
the WebUI in the automated tests. **Not verified:** running a generated installer on a computer, a certificate from a
real certificate authority (so Windows' own verdict on the signature), and (until the CI jobs for them have run) NSIS
and `osslsigncode` from Debian inside the Docker image. Try the installer on one machine first.

## Web client: control a device in the browser

Click a device's ID (on the Devices page or the device's own page) and choose **Open in browser**: it starts a
RustDesk session in a browser tab, with screen, keyboard and mouse, clipboard, file transfer and audio and nothing
to install. The other choice, **Open in RustDesk**, starts the installed RustDesk client as the ID always did; where
the browser client is off, the ID goes straight to RustDesk. It is off until you switch it on:

```env
WEB_CLIENT_ENABLED=true
RUSTDESK_ID_SERVER=rustdesk.example.com   # already needed for the Deploy page
RUSTDESK_KEY=<the contents of hbbs's id_ed25519.pub>
```

**How it works.** A browser cannot open the RustDesk TCP connections, but `hbbs` and `hbbr` also listen on
WebSocket ports (21118 and 21119). The client (source in [`webclient/`](webclient/), built into
`src/rustdesk_api/web/static/webclient/`) speaks the RustDesk protocol over WebSockets, and this server bridges
the browser to those two ports: the browser opens `/api/v1/webclient/ws/id` and `.../relay` here, and the server
opens the matching socket to hbbs / hbbr and copies frames both ways. So `hbbs` and `hbbr` must be reachable from
the machine this server runs on. It dials `ws://<host of RUSTDESK_ID_SERVER>:21118` and
`ws://<host of RUSTDESK_RELAY_SERVER, else the ID server>:21119`; if they are elsewhere (another container, a
private address) set `WEB_CLIENT_HBBS_URL` and `WEB_CLIENT_HBBR_URL` (`ws://` or `wss://`). The video always goes
through the relay: a browser cannot hole-punch to a peer.

**Who may use it, and what the server checks.**

- Administrators, the owner of a device, and users a device is shared with the **control** permission. A **view**
  share does not get a browser session: a session is control of the machine, and its view-only mode would only be
  the browser's own setting, which the person using it could change.
- Starting one is `POST /api/v1/webclient/sessions`: it needs a signed-in browser session (not an API key) and
  the CSRF header, and it is written to the audit log (*Logs > Activity*: "opened the web client on device ...").
  It answers with a two-minute ticket for that one device, set as an `HttpOnly` cookie (not in the WebSocket
  address, which ends up in access logs).
- The bridge accepts a WebSocket only with the session, that ticket and a same-origin `Origin`, and re-checks the
  device permission when it connects, so a share withdrawn meanwhile counts. It reads the two plain messages that
  name a device, the request on the ID socket and the request to be paired on the relay, and closes the socket if
  they name another device, so a ticket for one device cannot be used to reach another. It cannot look inside the
  rest of a session: that is encrypted end to end between the browser and the device.
- At most `WEB_CLIENT_MAX_SESSIONS` (10) sessions are open at once.
- The device's password is typed into the client's own screen and goes to the device, not to this server. The
  client's "Save password on this device" is switched off, because what it stored (a salted hash of the password)
  logs in like the password does.

**Browsers.** The client needs WebCodecs, which browsers only offer on **HTTPS** (or `localhost`): put the server
behind TLS (see [Reverse proxy setup](#reverse-proxy-setup)). On plain `http://` it falls back to H.264 through the
browser's media player, without frame statistics and with fewer features. Chrome and Edge are what the client was
written for; recent Firefox and Safari implement WebCodecs too, but nothing was tried in them, and audio needs
`AudioDecoder`, which Safari may lack. The statistics panel shows the codec and whether it decodes in **hardware
or software**; on Chromium the client asks for the hardware decoder where the browser reports one, and falls back
to whatever the browser picks if that fails. Measured on Edge 153 with a GPU, decoding 1080p at 60 frames per
second used about 5% of one CPU core in hardware (H.264, VP9, AV1) and 23-26% (H.264), 35-39% (VP9) or 55-61% (AV1)
in software; VP8 has no hardware decoder there and used 26%. On that machine the browser's own default already
chose hardware, so asking for it changed nothing; it matters only where the default would not.

**H.265.** H.265 (HEVC) is offered to the device where the browser says it can decode it; Chromium has no software
decoder for it, so that means the graphics hardware (on Edge 153 with a GPU a test stream from x265, sent through the
client's own video code, decoded to every picture, at the right size). It has not been tried against a real RustDesk
device, and a hardware decoder can accept H.265 and still fail on a real stream, so the client watches for it: if the
decoder errors, or gives no picture within 5 seconds of its first data, the client first retries without asking for
hardware, then stops offering H.265 for that session and the device switches to another codec. **Video codec** in the
menu (the three dots) shows what is on offer and lets you pick one; *Automatic* leaves the choice to the device.

**When it does not connect.** The client itself only says "ID server connection lost", which means a socket closed
before hbbs answered. So opening the client from a device first runs a check (`GET /api/v1/webclient/check?device_id=...`): this
server opens a WebSocket to hbbs and to hbbr, sends hbbs the same request the browser will send for that device
and says what came back, in words: *cannot resolve the host*, *connection refused*, *no answer within 4 s*, *answered
HTTP 404, not a WebSocket*, *hbbs says the device is offline*, *the ID server does not know this ID*, *refused the
key* (`RUSTDESK_KEY` differs from hbbs's `id_ed25519.pub`), *closed the connection without answering*. Administrators
see the addresses and the exact reason, other users only a general sentence; **Try anyway** starts the client
regardless. The bridge also logs, at warning level and without any secret, why it turned a browser away (no ticket,
an `Origin` that is not the `Host` the server was addressed as - a reverse proxy must pass the original `Host` -, a
device that is not the ticket's, `WEB_CLIENT_MAX_SESSIONS` reached) or that hbbs closed its socket without saying
anything; the newest of these is also in the administrator's check. The usual causes are hbbs and hbbr not being
reachable *from this server* (another container or host, a published port missing, the public name resolving to the
router's own address from inside the network: set `WEB_CLIENT_HBBS_URL` / `WEB_CLIENT_HBBR_URL` to an address that
works from here), a reverse proxy that does not pass WebSocket upgrades, and a key that differs from hbbs's.

**Look.** The client wears the WebUI's theme: light or dark (including "system") and the accent color chosen under
**Appearance**, read from the same per-browser setting, so it matches the pages around it. The connect screen is the
sign-in card's twin: the device's ID (fixed, chosen by the WebUI) and the password field, no bar above it. When the
remote screen appears, so do a flat bar and a dock along the bottom (**Keyboard**, input mode, **Type**, **Clipboard**,
**Terminal**, **Camera** and **Record** where the device and the browser offer them, and **Files** and **Chat**), all
drawn with the WebUI's surfaces and icons. The bar carries the device (the remote user, its
ID and system), the stream's numbers (codec with hardware or software decoding, resolution, frames per second, bitrate,
the round trip the remote device reports, and on wider windows decode time, dropped frames, time connected and the remote
RustDesk version) and the view controls with
**Disconnect**. **Chat** is a small window in the bottom right corner of the remote screen, like a messenger: drag its
top or left edge (or the corner) to resize it, click its title to minimize it to a bar (a badge counts unread
messages), and close it with the cross; its size is remembered in the browser.

**On-screen keyboard.** **Keyboard** opens a full keyboard over the bottom of the remote screen (US layout: function
keys, the number row, the letters, Tab/Caps/Enter/Backspace, the navigation block and the arrows); drag it by its
title bar. **Ctrl**, **Shift**, **Alt** and **Win** latch: tap one and it applies to the next key or click only, tap it
twice quickly and it stays held until you tap it again (Shift also changes the letters shown). So Ctrl, then C, is
Ctrl+C; Ctrl, Alt, then Del is Ctrl+Alt+Del, sent as the remote device's own key for it; and Ctrl held down while you
click the remote screen is a Ctrl-click. Above the keys, one tap sends a common combination: Ctrl+Alt+Del,
Ctrl+Shift+Esc, Alt+Tab, Alt+F4, Win+D, Win+R, Lock, and Ctrl+C, V, X, Z and A. A held key repeats. Your own keyboard
still works while it is open, and closing it lets go of anything latched. It follows the device's keyboard permission
and is unavailable in view-only mode. The keys drawn are the US ones and send the character shown, so a remote layout
that differs types what it maps that character to. For national characters the title bar has a layout list (**US** or
**Polski**; Polski is the first choice for a Polish browser, and the choice is remembered): in **Polski** the right Alt
key is **AltGr**, and AltGr then a letter types its Polish form (ą ć ę ł ń ó ś ź ż, and € on U; with Shift the
capitals) as that character, whatever layout the remote device has, and the letters on the keys change to show it.
AltGr with any other key is Ctrl+Alt, as on a Windows keyboard; in **US** the right Alt is a plain Alt.

**Type, Clipboard, Record.** **Type** opens a window to write or paste text into; **Type on remote device** (or
Ctrl+Enter) sends it as key presses, so it works where the clipboard does not: a sign-in screen, a password field,
a session inside a session. It can press Enter afterwards, has a speed (Fast, Normal, Slow, for remote applications
that lose keys), shows how far it is and can be stopped. The text is not kept: it is cleared once typed, when the
window is closed (Esc) and when the session ends, and nothing latched on the on-screen keyboard joins it.
**Clipboard** opens a small menu: **Send my clipboard to the remote device** copies what is on this computer's clipboard
(the browser asks for permission the first time), and **Share clipboard text** turns clipboard sharing on or off for
the session; while it is on, text copied on the remote device lands on this computer's clipboard by itself. There is
no question about the clipboard when a session starts. **Terminal** (a shell on the remote device), **Camera** (its
camera) and **Record** (the session to a file on this computer; nothing is uploaded, and the button turns red and
says **Stop** while it runs) sit in the dock and are shown only where the device and browser support them; they are
greyed out where the device or view-only mode forbids them.

**The menu.** The three dots hold what changes the picture and the remote device: image quality, frame rate, video
codec, the remote cursor, sound and a **Remote device** section (restart, ask for administrator rights, privacy
mode, block the remote user's keyboard and mouse, lock the screen, lock when disconnecting), each with a tooltip
that says what it does. A device that offers several privacy modes shows them by the method's name (magnifier,
virtual display, exclude from capture) instead of the internal name it reports.

**File transfer.** **Files** opens a file manager over the remote screen with two panes: this computer on the left and
the remote computer on the right, each with its own path, sortable columns (folders stay on top), and buttons for a
new folder, rename and delete. Select items in a pane (click, Ctrl/Shift-click, or Space and the arrow keys) and press
**Send** (left to right) or **Receive** (right to left) between the panes, or drag rows from one pane onto the other.
Dragging files in from the desktop onto the remote pane also sends them. The queue below shows every transfer with its
progress and can cancel it. In Chrome and Edge the left pane browses a real folder you open (the browser asks first);
in other browsers it holds the files you add, and received files go to the Downloads folder. Keys, if you like them:
Tab switches pane, Enter opens a folder, Backspace goes up, typing a name jumps to it, Ctrl+A selects all, Delete
deletes (after asking), Esc closes.

| The file manager | Light | Dark |
| ---------------- | ----- | ---- |
| Two panes with Send and Receive between them, the transfer queue below | [webclient-files-light.png](screenshots/webclient-files-light.png) | [webclient-files-dark.png](screenshots/webclient-files-dark.png) |

**Reverse proxy.** Let the WebSocket upgrade through on `/api/v1/webclient/ws/` (Nginx: `proxy_http_version 1.1;`
`proxy_set_header Upgrade $http_upgrade;` `proxy_set_header Connection "upgrade";`, and a long `proxy_read_timeout`).
Do not expose 21118 and 21119 to the internet for this: community guides warn that hbbs and hbbr take the peer's
address from a header on those ports, so anyone who can reach them directly could forge it. Keep them reachable
only from this server.

**Verified and not.** Verified with the real client in a real browser: the page and its WebAssembly load under the
server's content security policy, the ticket and session open the bridge, and the client's first message reaches a
stand-in hbbs for the right device (the bridge is also tested with real WebSocket servers standing in for hbbs and
hbbr, using frames encoded by the client's own code). **Not verified:** a whole session against a real `hbbs`,
`hbbr` and RustDesk client (sign-in, video, input, files), Firefox and Safari, and hardware other than one test
machine. Try it on a spare device first.

**Licence.** The client is AGPL-3.0, taken from [CortenDesk](https://github.com/Vaso73/cortendesk)'s web client and
changed (see [`webclient/NOTICE`](webclient/NOTICE)); the rest of this repository is MIT. The client's screens
carry no version or source text; its source, licence and origin are in [`webclient/`](webclient/) (see
[`webclient/NOTICE`](webclient/NOTICE)). To change the client:
`cd webclient && npm ci && npm run build` (it needs Node.js 20; running the server does not).

## Default strategy and fleet hygiene

- **Default strategy.** Mark one strategy as the default (**Strategies**, *Make default*): every device that has no
  strategy of its own and none through its group receives it with its next heartbeat, so a new machine starts with your
  baseline instead of the client's defaults. A device's own strategy, then its group's, win over it. The dashboard
  counts the devices that would get no strategy at all.
- **Archived devices.** With `DEVICE_STALE_DAYS` set (default `0`, off) a device unseen for that long is archived:
  it leaves the default list and the counts, stays under the *Archived* status filter (and in search), and comes back
  by itself when it reports. Devices flagged for offline notifications are never archived. Devices can also be archived
  and restored by hand and in bulk.
- **Outdated clients.** With `MIN_CLIENT_VERSION` set (for example `1.4.0`) devices reporting an older client get an
  *Outdated* badge and are counted on the dashboard. A device that reports no readable version is not flagged.
- **New devices** in the last 24 hours, outdated clients, devices without a strategy and archived devices are listed
  on the dashboard with a link to where to act on them.

## Languages

The WebUI comes in English, Polish, French, German, Spanish and Simplified Chinese. It starts in the first of those your browser asks for
and remembers a choice made under **Appearance** (a cookie, per browser, like the theme). English is the source
text; the other languages are catalogs (`frontend/i18n/*.txt`, one line per phrase) that `scripts/build_i18n.py`
turns into `static/i18n/<lang>.js`, and a small script (`static/js/i18n.js`) translates what is on the page, including
what the other scripts add later. Anything without a translation stays English, so a page may be partly translated:
the strategy option names and their help, server error messages and text a client or a person supplied are not (a
phrase someone types that is *exactly* a UI phrase would be translated too). Notifications and e-mails are English.
The translations were written for this project and have not been reviewed by native speakers; corrections are welcome
as pull requests to the catalog files. To add a phrase, add its line to a catalog file and run
`python scripts/build_i18n.py`; `pytest` fails if the generated files are out of date.

## Database

SQLite is the default and first-class database (`DATABASE_URL=sqlite:///./data/rustdesk.db`).
Schema changes are managed with Alembic migrations under
`src/rustdesk_api/db/migrations/`. Migrations are applied automatically on startup
(`python -m rustdesk_api` / `rustdesk-api serve`), and can also be applied explicitly:

```powershell
rustdesk-api migrate
```

## First-run setup

On first start, with no users in the database, the WebUI redirects to `/setup` to create the
first administrator account. After that account exists, `/setup` is permanently disabled
(`POST /api/v1/auth/setup` returns 403). Registration of additional accounts through the WebUI
is controlled by `ALLOW_REGISTRATION` (default `false`; see Accounts and access). Otherwise use
`rustdesk-api create-admin` or the Users admin screen.

## RustDesk client configuration

Point your RustDesk client's `--api-server` (or the equivalent client setting) at this server's
external URL, e.g. `http://your-server:21114`. Configure `RUSTDESK_ID_SERVER`,
`RUSTDESK_RELAY_SERVER` and `RUSTDESK_KEY` in your environment to match your `hbbs`/`hbbr`
deployment - this project does not run or replace those services.

**Do not use `https://...:21114` as the API server.** The client deletes `:21114` from any `https://` API
server address (`get_api_server` in the client's `src/common.rs`; only a build-time option disables this), so
`https://example.com:21114` is silently used as `https://example.com` - port 443, usually another web server,
and login fails with `FormatException ... <html>`. Plain `http://host:21114` is not affected. For HTTPS put the API
on another port (`https://example.com:21120`) or, better, on its own host name on 443
(`https://rustdesk.example.com`, reverse-proxied to this server), and enter that in the client. With the API
server field empty the client assumes `http://<id server>:21114`.

### Android clients

An Android device reports to the server only while the app's service is running (the Share Screen tab's **Start
service**). With the service stopped the app can still sign in, which registers the device with just its ID and
address, but it sends no heartbeat and no system info - so the device shows no host name, OS or version, and goes
offline once `DEVICE_ONLINE_TIMEOUT` passes. Start the service and the details appear within seconds. This is how
the client works, not a server setting, and a phone whose service is off cannot be connected to either.

**Address book mode.** The client decides between its newer address book (personal and shared
books, per-item changes) and the old "Legacy address book" by asking the server, and this
server answers for the newer one by default. If a client misbehaves with it, set
`ADDRESS_BOOK_LEGACY_MODE=true` to put every client back on the legacy book. Both modes use the
same personal book, so nothing is lost by switching.

**Saved passwords in shared address books.** A shared book's per-entry connection password is
sent to the server *in clear* by the client (a personal book's is already encrypted by the
client), and the client expects to get it back. This server therefore stores it only encrypted
(Fernet), with a key you provide, and only if you provide one:

```powershell
rustdesk-api generate-key        # prints a key; put it in .env as DATA_ENCRYPTION_KEY=...
```

Without `DATA_ENCRYPTION_KEY` the password is accepted and discarded, so "save password" in a
shared book does not persist. Notes:

- Everyone who can *read* a shared book receives its saved passwords (that is what a shared
  book with saved passwords is); the WebUI and the management API never show them.
- The key is separate from `SECRET_KEY`. Back it up separately from the database: with a lost
  key the address book stays intact but the saved passwords are gone (they are simply not
  offered to the client any more).
- Rotate by putting a new key first and keeping the old one after it
  (`DATA_ENCRYPTION_KEY=<new>,<old>`), running `rustdesk-api rotate-data-key`, then removing the
  old key.

**`https://` API server URLs.** The client's login and address-book calls use strict TLS
validation with no override, so a self-signed certificate is rejected there (its background
reporting is more lenient). Use a certificate from a publicly trusted CA behind a reverse proxy,
or install your own CA in the client machine's OS trust store. Details and the source references
are in `docs/rustdesk-compatibility.md`.

### Moving clients from an older API server

A common starting point: the clients were installed against an earlier API server that answered on plain HTTP,
port 21114, on the same host as `hbbs`/`hbbr` (this is also where a client looks when its **API server** field is
empty: `http://<id server>:21114`). You want this server to take over from it without touching every machine,
and to end up on HTTPS. An example, with made-up names:

- `hbbs` and `hbbr` run on `example.com`; the clients have ID server `example.com` and API server empty (or
  `http://example.com:21114`);
- this server sits behind a TLS reverse proxy at `https://rustdesk.example.com`.

**1. Keep answering the old address.** Put this server where the old one was.

- Without a reverse proxy, publish it on 21114 (`-p 21114:21114`) and forward that port to the host.
- Behind a reverse proxy, add a **plain-HTTP** listener on a spare port (say 21125) that forwards to this server
  and accepts **any host name** - the old clients send `Host: example.com:21114`, and a rule bound to another name
  answers `404` - and forward the router's external port 21114 to 21125.

The old clients' heartbeat and system-info uploads carry no login, so their devices appear here by themselves at
their next check-in (as new records here: nothing is imported from the old server's database, and users and
address books have to be created here). Check it from outside your network:
`curl http://example.com:21114/api/version` should return this server's JSON. An HTML `404` from the proxy means
no rule matched the request.

**2. Know what plain HTTP costs.** Host names, user names, operating systems and public addresses of the
clients cross the internet unencrypted, and anyone who *signs in* from a client that is still on it sends the
password unencrypted too. Treat it as temporary and do not sign in from those clients. With
`WEBUI_ALLOWED_NETWORKS` set, outsiders cannot open the WebUI or the management API through that address either
(the client endpoints stay reachable, as they must).

**3. Move the clients.** On **Strategies** create a strategy whose only setting is **API server**
`https://rustdesk.example.com` (the *Servers* section; see [Managing clients](#managing-clients)), and assign it to
**one test device** first. After that device's next heartbeat it talks to the HTTPS address: confirm that its
*last seen* keeps updating and the proxy log shows its requests. Then assign the strategy to a group or to more
devices. Leave ID server, relay server and key empty unless `hbbs`/`hbbr` are moving as well - a client given
wrong values there cannot be corrected from this server.

**4. Close the old address.** When every client has moved, remove the port-21114 forward (and the plain-HTTP
listener). Do not try to serve HTTPS on 21114: the client removes `:21114` from `https://` addresses (see above).

The plain-HTTP heartbeat and system-info path was checked with `curl` against a real deployment; pushing the
strategy to a real older client has not been observed yet, so do step 3 on one machine before the rest.

## Reverse proxy setup

The application works without a reverse proxy for local development. For production, put it
behind Nginx/Caddy/Traefik/Apache with TLS termination, and:

- set `EXTERNAL_URL` to the public HTTPS URL
- set `SECURE_COOKIES=true`
- set `TRUSTED_PROXIES` to the proxy's IP so `X-Forwarded-For` is honored (never trusted from
  arbitrary clients otherwise)
- pass WebSocket upgrades on `/api/v1/ws/devices` (live device status) and, if you use the
  [web client](#web-client-control-a-device-in-the-browser), `/api/v1/webclient/ws/`

### Local HTTPS testing (self-signed, no reverse proxy)

For quick local testing over `https://` without installing a reverse proxy, uvicorn can terminate
TLS directly using a self-signed certificate:

```powershell
# Generate a dev-only cert (certs/ is not in the repository; create the folder first)
openssl req -x509 -newkey rsa:2048 -nodes `
  -keyout certs/dev.key -out certs/dev.crt -days 825 `
  -subj "/CN=rustdesk-api-server-dev" `
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1,IP:<your-lan-ip>"

rustdesk-api serve --ssl-certfile certs/dev.crt --ssl-keyfile certs/dev.key
# or set SSL_CERTFILE / SSL_KEYFILE in .env
```

`certs/` is gitignored - never commit real certificates or keys. This does **not** exercise
reverse-proxy header handling (`TRUSTED_PROXIES`, `X-Forwarded-Proto`) since there's no proxy in
front; use an actual Nginx/Caddy/Traefik instance for that.

A self-signed cert is untrusted by default:

- Browsers will show a warning you have to click through (or import `certs/dev.crt` into your
  OS's trusted root store yourself, if you want it trusted silently - this project won't do that
  for you, since it changes system trust settings).
- The RustDesk desktop client's login and address-book requests validate TLS certificates
  strictly and, by default, cannot be told to accept a self-signed one (read from the client
  source; its heartbeat/audit requests do fall back to accepting it). Use `http://` for local
  testing, or a certificate from a trusted CA.

## Security recommendations

- Always set a strong, unique `SECRET_KEY` in production
- Set `DATA_ENCRYPTION_KEY` if you want saved passwords in shared address books (see above), and keep it out of the database backups
- Keep `ALLOW_REGISTRATION=false` unless you specifically need open registration, and leave
  `REGISTRATION_REQUIRES_APPROVAL=true` when you do
- If you use single sign-on, keep `OIDC_LINK_BY_EMAIL` off unless you trust the provider, and never use
  `OIDC_AUTO_CREATE_USERS` without `OIDC_ALLOWED_EMAIL_DOMAINS` (the server will not start that way)
- If you use LDAP, prefer `LDAP_SERVER_URL=ldaps://...` (or `LDAP_USE_STARTTLS=true`) so the bind password
  and directory answers are not sent in the clear, and only set `LDAP_ADMIN_GROUP_DN` for a group you control
- Give roles the narrowest matrix that does the job, and remember that creating or editing roles and user
  groups is administrator-only by design, not something a delegate can be given
- Keep `DEVICE_UUID_REBIND=approve` (the default), consider `NEW_DEVICE_POLICY=approve` if strangers might reach
  the server, and consider `WEBUI_ALLOWED_NETWORKS` if the WebUI need not be
  reachable from everywhere
- Treat API keys like passwords; prefer *read* keys, and revoke ones that are no longer used
- Run behind TLS in production (`SECURE_COOKIES=true`)
- Restrict `CORS_ORIGINS` to the origins that actually need API access
- Back up `data/rustdesk.db` regularly (see Backup/restore below)
- **Outbound IP lookups:** hovering a public IP in the WebUI makes this server query
  `rdap.org` / the regional registry (ARIN, RIPE, APNIC, ...) for it. Only public addresses
  are ever sent (private/LAN ones never leave the server), only when a user hovers, results
  are cached for 24 hours and capped by `IP_LOOKUP_MAX_PER_MINUTE`. Set
  `IP_LOOKUP_ENABLED=false` to make no outbound requests at all.
- Several RustDesk client endpoints (`/api/heartbeat`, `/api/sysinfo`, `/api/audit/*`) are
  unauthenticated by protocol design, so anything reaching this server can submit hostnames,
  peer names and file names. The WebUI treats all of it as hostile: every value is HTML-escaped
  before display (`escapeHtml()` in `web/static/js/app.js`), and `tests/integration/test_web_security.py`
  fails the build if a template interpolates an untrusted field without escaping it. Keep that
  rule when adding pages. Prefer not exposing the API port directly to the internet; put it behind
  a VPN or a reverse proxy that restricts access if your clients allow it.

- **Content-Security-Policy:** WebUI pages are served with `script-src 'self'; script-src-attr
  'none'`, so the browser refuses inline `<script>` blocks, `on...=` attributes and `javascript:`
  code even if markup is ever injected. Page code therefore lives in files under
  `web/static/js/` (`pages/<page>.js`); do not add inline scripts or handlers to templates - use
  `data-*` attributes and `addEventListener` (a delegated listener in `app.js` already handles
  clickable table rows via `data-href`). `tests/integration/test_web_security.py` fails the build
  if one appears. Styles are not restricted. The generated `/docs` and `/redoc` pages need an
  inline script and a CDN, so they keep the basic policy (no plugins, no framing, same-origin
  forms); set `API_DOCS_ENABLED=false` in production to remove them. If a reverse proxy adds its
  own `Content-Security-Policy` header, the browser enforces both, so the stricter one wins.

## Backup / restore

Recommended: take a live, consistent snapshot without stopping the application, using SQLite's
own `VACUUM INTO` (this is what `rustdesk-api backup` does under the hood):

```powershell
rustdesk-api backup
# or choose the destination explicitly:
rustdesk-api backup --output D:\backups\rustdesk-2026-09-18.db
```

With no `--output`, the backup lands in `BACKUP_DIR` (default `<database directory>/backups`) as
`rustdesk-<UTC timestamp>.db`. The server also makes backups by itself, see Database backups above. The command refuses to overwrite an existing file at the destination.

A backup of the database holds the shared-book passwords only in encrypted form; keep
`DATA_ENCRYPTION_KEY` somewhere else, and remember a restore needs the same key.

Restoring is just putting a backup file back as `data/rustdesk.db` (application stopped) and
restarting.

Simplest fallback approach (application must be stopped first):

```text
1. Stop the application
2. Copy data/rustdesk.db (and the -wal/-shm files, if present) elsewhere
3. Restart the application
```

Copying an actively-written SQLite database file without stopping the application, and without
using a SQLite-aware backup tool, is not guaranteed to produce a consistent copy - use
`rustdesk-api backup` instead when the application needs to stay running.

## API documentation

With `API_DOCS_ENABLED=true` (the default in development), interactive docs are available at:

- `/docs` (Swagger UI)
- `/redoc`
- `/openapi.json`

Set `API_DOCS_ENABLED=false` to disable these in production if desired.

## Development

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
ruff check .
ruff format --check .
pytest
python -m rustdesk_api
```

### Changing the WebUI text

The WebUI is written in English; the other languages are the catalogs in `frontend/i18n/*.txt` (one line per phrase,
`English || Polish || French || German || Spanish`, `{1}` for a value put in at run time, `@id` for a paragraph with
markup that a template marks with `data-i18n-html="id"`). After changing them run `python scripts/build_i18n.py`
(standard library only, no Node) and commit the generated `src/rustdesk_api/web/static/i18n/*.js`; `pytest` checks the
catalogs are well formed, the generated files are current and every `t("...")` in the scripts has an entry. A text a
script assembles from pieces should go through `t("... {1} ...", [value])` as a whole sentence.

### Changing the WebUI styles

The WebUI uses Tailwind CSS, compiled ahead of time into the committed file
`src/rustdesk_api/web/static/css/tailwind.css`. **Node.js is only needed to rebuild that file - not
to run or deploy the server.** After adding or changing Tailwind classes in a template or in
any script under `static/js/`:

```powershell
npm install        # once
npm run build:css  # or: npm run watch:css
```

Commit the regenerated CSS. `tests/integration/test_web_assets.py` fails if it is out of date (it
is skipped when `npm install` has not been run). Theme colors live in `frontend/tailwind.css`
(CSS variables) and the accent palettes in `tailwind.config.js`.

## Testing

```powershell
pytest
```

Tests use temporary SQLite databases and do not depend on a developer's local database. Each test has its own
database and uses no fixed port, so they can run in parallel: `pytest -n auto` (this is what CI does) uses every
core; plain `pytest` runs them one after another. The tests hash passwords with Argon2 at minimal cost to keep
them fast; the server itself always uses the normal settings.

If Node.js is installed, `tests/web/pages_smoke.js` (run by pytest) executes the WebUI's page scripts against a
stub DOM: it catches a script that reads an element its template lacks, throws while rendering, or sends the
wrong request for the bulk-action, timeline, API-key, session and reset-link flows. It cannot judge layout, so
look at new pages in a browser as well.

## Troubleshooting

- **"database is locked" errors**: SQLite's WAL mode and a 5s busy timeout are enabled by
  default; if you still see this under heavy concurrent load, consider PostgreSQL (not yet
  supported, see CLAUDE.md section 27) or reducing concurrent writers.
- **First-run setup page won't go away**: check that `python -m rustdesk_api` is pointed at the
  same `DATABASE_URL` you created the administrator account in.
- **RustDesk client can't log in**: check that the client's **API server** field has the `http://` (or
  `https://`) prefix, and read the server log for the request it received. Only RustDesk 1.4.9 on Windows
  has been tried against this server - see `docs/rustdesk-compatibility.md`.
- **An Android device shows only its ID, IP and dates**: its service is stopped - see
  [Android clients](#android-clients). Start the service in the app.
- **Docker: "unable to open database file"** with a `./data:/app/data` bind mount on Linux: the container
  user (uid 10001) cannot write to a folder Docker created as root. Use the default named volume, or
  `sudo chown 10001:10001 data`.

## Contributing

Issues and pull requests are welcome. Before opening a pull request, run what CI runs:

```powershell
ruff check .
ruff format --check .
pyright
pytest
```

Changes that touch the RustDesk-facing endpoints should say what was observed (a client capture, or the
client source) and update `docs/rustdesk-compatibility.md`. Please do not put real device IDs, uuids,
hostnames, keys or passwords in issues, tests or docs. To report a security problem see
[SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE), except the browser client in [`webclient/`](webclient/) (and its built files in
`src/rustdesk_api/web/static/webclient/`), which is AGPL-3.0-only; see [`webclient/NOTICE`](webclient/NOTICE).
