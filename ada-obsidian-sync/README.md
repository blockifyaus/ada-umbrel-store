# Obsidian Sync (`ada-obsidian-sync`)

Self-hosted **CouchDB** for the Obsidian **Self-hosted LiveSync** plugin. It keeps
the notes in your Obsidian vault in sync across your **Android phone**, your
**Windows PC**, and this **Umbrel** — with the Umbrel holding a complete,
always-current copy of the vault (your backup).

---

## 1. How it works

```
  Android Obsidian ──┐
  Windows Obsidian ──┼──  Self-hosted LiveSync plugin  ──►  CouchDB (this app, on the Umbrel)
  (any other PC)   ──┘                                        = single source of truth
                                                              = your backup
```

- Every device runs Obsidian with the **Self-hosted LiveSync** community plugin.
- The plugin talks to the **CouchDB** database that this app runs on the Umbrel.
- CouchDB is the single source of truth. Edit a note on any device → the change is
  pushed to CouchDB → every other device pulls it within seconds.
- **Latest edit wins.** In normal use (you edit one device at a time) the newest
  edit always propagates to the others. If the *same* note is edited on two
  devices while both are offline, LiveSync detects the conflict when they
  reconnect and surfaces it for you to resolve — it does not silently drop a version.
- **Umbrel = backup.** The database lives on the Umbrel and is always current, so
  the Umbrel holds a complete copy of the vault. You do **not** need to run
  Obsidian on the Umbrel itself — the CouchDB database *is* the backup.

**HTTPS note (important):** the official LiveSync docs state that *Obsidian Mobile
requires HTTPS with a valid certificate; plain HTTP is only suitable for a trusted
local connection from a desktop device.* So:

- **Windows / desktop** can connect over plain HTTP on your local network.
- **Android** must connect over HTTPS. This app exposes CouchDB on a raw HTTP port;
  we add HTTPS with **Tailscale Serve** (one command on the Umbrel, using the
  Let's Encrypt certificate Tailscale already issues for your MagicDNS name). See
  section 4.

---

## 2. The add-on code, line by line

The app is four files. Here is exactly what each line does.

### 2.1 `umbrel-app.yml` — the app manifest

This tells umbrelOS what the app is, which port it uses, and how credentials are
shown. Field by field:

```yaml
manifestVersion: 1        # Manifest schema version. 1 = stable; 2.0 adds newer features.
id: ada-obsidian-sync     # Unique app id. Must equal the folder name and start with the
                          # store id ("ada-"). This is what umbrelOS keys everything to.
category: productivity    # Category shown in the App Store.
name: Obsidian Sync       # Display name.
version: "1.0.0"          # App package version (quoted so YAML keeps it a string).
tagline: Keep your Obsidian notes in sync across phone, Windows, and this Umbrel
                          # One-line summary shown under the name.
description: >-           # YAML "folded" scalar: long text, blank lines = paragraphs,
  ...                     # bullet items. This is the full store description.
releaseNotes: ""          # Shown on update. Empty for the first release.
developer: Ada            # Developer name.
website: ""               # Optional homepage (empty here).
dependencies: []          # No other apps required.
repo: https://github.com/blockifyaus/ada-umbrel-store   # Where the code lives.
support: https://github.com/blockifyaus/ada-umbrel-store/issues  # Where to get help.
port: 5984                # Host port umbrelOS uses for the app's URL (CouchDB's
                          # standard port). Unique on this node (4006/4007 are taken).
icon: https://raw.githubusercontent.com/blockifyaus/ada-umbrel-store/main/ada-obsidian-sync/icon.png
                          # Full hosted URL to the app icon (community stores allow this).
path: ""                  # Optional sub-path (empty = open at the port root).
defaultUsername: "admin"  # Username pre-filled/shown for the app's credentials.
defaultPassword: ""       # Password is NOT stored here — see deterministicPassword.
deterministicPassword: true
                          # umbrelOS derives a stable per-install password from the app's
                          # entropy and DISPLAYS it in the app's settings UI. The plugin
                          # uses that password. Nothing secret is committed to git.
submitter: Ada            # Who submitted it to the store.
submission: https://github.com/blockifyaus/ada-umbrel-store  # Submission repo.
```

### 2.2 `docker-compose.yml` — the CouchDB service

```yaml
services:

  couchdb:
    # Official CouchDB image. The digest (@sha256:...) pins the exact image and is
    # multi-arch (linux/arm64 for this Raspberry Pi + linux/amd64). Pinning by digest
    # is what umbrelOS requires so installs are reproducible and never pull "latest".
    image: couchdb:3.4@sha256:d9b6609989f1d47822e84005946cecc2fd49e4be5e4f35da960d4379f6c60de0

    # Restart the container if it ever exits (crash, reboot). "on-failure" = only
    # restart on non-zero exit, not on a clean stop.
    restart: on-failure

    # Run as umbrelOS's app-data uid (1000:1000). umbrelOS creates the bind-mounted
    # data dir owned by 1000:1000, so the container must run as that uid to write to
    # it. This is the uid the official LiveSync Traefik example uses; it avoids the
    # "owned by uid 5984" permission problem the raw Docker docs warn about.
    user: "1000:1000"

    environment:
      # The CouchDB admin login the LiveSync plugin will use.
      COUCHDB_USER: admin
      # ${APP_PASSWORD} is injected by umbrelOS at install time (the deterministic
      # password described above). It is never written to this file or to git.
      COUCHDB_PASSWORD: ${APP_PASSWORD}

    volumes:
      # Left: the CouchDB database files on the Umbrel (persistent app data).
      # Right: where CouchDB looks for them inside the container. This is what makes
      # the vault survive restarts and app updates — it lives under APP_DATA_DIR.
      - ${APP_DATA_DIR}/data/couchdb:/opt/couchdb/data
      # Left: the rendered config file (umbrelOS renders livesync.ini.template into
      # ${APP_DATA_DIR}/livesync.ini on every install/start/update).
      # Right: mounted read-only into CouchDB's local.d config drop-in directory.
      - ${APP_DATA_DIR}/livesync.ini:/opt/couchdb/etc/local.d/livesync.ini:ro

    # Raw host port, NO app_proxy. The Obsidian plugin is a "companion client": it
    # cannot send umbrelOS login cookies, so it must reach CouchDB directly. The
    # packaging spec explicitly allows a raw port for this case. CouchDB is still
    # password-protected (require_valid_user below) and only reachable on your
    # LAN / Tailscale — never opened to the public internet by this app.
    ports:
      - "5984:5984"       # host 5984 -> container 5984 (CouchDB's default port).
```

### 2.3 `livesync.ini.template` — the CouchDB settings LiveSync needs

umbrelOS renders this template (substituting any `$vars`; there are none, so it is
copied verbatim) and mounts it read-only as CouchDB's `local.d/livesync.ini`.

```ini
; [couchdb] — core database engine settings.
[couchdb]
single_node = true            ; Single-server mode (no clustering). Correct for one Umbrel.
max_document_size = 50000000  ; Allow documents up to ~50 MB (notes with big attachments).

; [chttpd] — the HTTP API layer the plugin talks to.
[chttpd]
require_valid_user = true     ; REQUIRE a login for every request. This is the password
                              ; gate — without it anyone reachable could read the vault.
max_http_request_size = 4294967296  ; Large request cap so big syncs aren't rejected.
enable_cors = true            ; Enable Cross-Origin Resource Sharing. Obsidian runs in a
                              ; webview with its own origin; CORS must be allowed or the
                              ; browser blocks every plugin request.

; [chttpd_auth] — authentication behaviour.
[chttpd_auth]
require_valid_user = true     ; (Same gate, auth section.)
authentication_redirect = /_utils/session.html  ; Where unauthenticated requests bounce.

; [httpd] — how the HTTP server binds.
[httpd]
WWW-Authenticate = Basic realm="couchdb"  ; Use HTTP Basic auth (what the plugin sends).
bind_address = 0.0.0.0        ; Listen on all interfaces so LAN + Tailscale can reach it.

; [cors] — exactly which web origins the plugin may call, and how.
[cors]
origins = app://obsidian.md,capacitor://localhost,http://localhost
        ; The three origins Obsidian uses: desktop app, mobile (Capacitor) app, and
        ; localhost. This is the official LiveSync allow-list — do not remove entries.
credentials = true            ; Allow cookies/auth headers cross-origin.
headers = accept, authorization, content-type, origin, referer  ; Headers the plugin sends.
methods = GET, PUT, POST, HEAD, DELETE  ; The HTTP methods sync uses.
max_age = 3600                ; Cache the CORS preflight for an hour (fewer round-trips).
```

### 2.4 `data/couchdb/.gitkeep`

An empty placeholder so git keeps the `data/couchdb/` directory in the repo.
umbrelOS deletes `.gitkeep` and bind-mounts that (empty) directory as the database
location. It is committed so a fresh install always has a valid mount target.

---

## 3. Install the server (on the Umbrel)

1. Open the **App Store** on umbrelOS.
2. Tap **⋯** (top right) → **Community App Stores** → add
   `https://github.com/blockifyaus/ada-umbrel-store` (if you haven't already).
3. Find **Obsidian Sync** and tap **Install**.
4. When it's installed, open the app's **settings** in umbrelOS — the generated
   password is shown there. **Copy it**; you'll enter it in Obsidian.
   (Username is `admin`.)
5. Confirm the app is running (the tile shows it green / "Open" works → CouchDB's
   Fauxton admin page appears).

> The database starts empty. The first Obsidian device you configure creates the
> database and uploads your vault — that's expected.

---

## 4. Add HTTPS for your phone (Tailscale Serve) — required for Android

Obsidian on Android only accepts **HTTPS**. Tailscale Serve gives you a valid
Let's Encrypt certificate for your MagicDNS name and forwards it to CouchDB. Run
this once on the Umbrel (umbrelOS → Settings → Advanced Settings → Terminal → App
→ a terminal app, or SSH into the Umbrel):

```bash
sudo tailscale serve --bg --https=8443 http://127.0.0.1:5984
```

What this does, piece by piece:

- `tailscale serve` — start a Tailscale Serve proxy (tailnet-only, not public).
- `--bg` — run it in the background so it survives reboots and the terminal closing.
- `--https=8443` — listen for HTTPS on port **8443** (443 is taken by umbrelOS, so we
  use a different port; any free port works).
- `http://127.0.0.1:5984` — forward to CouchDB's raw port on the same machine.

Result: `https://oldumbrel.dorper-mine.ts.net:8443` → CouchDB, with a trusted
certificate. **That is the address the Android plugin will use.**

Notes:
- The first HTTPS request is slower while Tailscale fetches the Let's Encrypt cert.
- If the command prints a `login.tailscale.com` URL and waits, open it and approve
  (this enables HTTPS certificates for your tailnet). Or enable **HTTPS Certificates**
  in the Tailscale admin console (DNS page) beforehand.
- Your **phone must have the Tailscale app installed and connected** to reach that
  hostname. (Your Windows PC also needs Tailscale if you use the HTTPS address there.)
- To stop it later: `sudo tailscale serve --https=8443 off`.

> Windows-only shortcut: if you only ever sync from PCs on your home LAN, you can skip
> this and use `http://<umbrel-lan-ip>:5984`. But for the phone, HTTPS is mandatory.

---

## 5. Install on Windows

1. Install **Obsidian** from https://obsidian.md (or your existing install).
2. Open your vault → **Settings → Community plugins → Turn off restricted mode →
   Browse** → search **Self-hosted LiveSync** → **Install** → **Enable**.
3. Click the **Welcome to Self-hosted LiveSync** notice to open onboarding.
4. **First device only:** choose **I am setting this up for the first time**.
   - If you already have a **Setup URI** from another device, choose
     **Use a Setup URI (Recommended)**, paste it + its passphrase, then
     **Test Settings and Continue**.
   - Otherwise choose **Configure a remote manually** → **Proceed with manual
     configuration**, then:
     - **End-to-End Encryption:** turn it **on** and set a strong passphrase (store it
       safely — it protects your notes; it is separate from the Setup-URI passphrase).
       Optionally enable **Obfuscate Properties**.
     - **Choose a synchronisation remote:** select **CouchDB** → **Continue to CouchDB
       setup**.
     - Enter the connection details:
       - **Server URL:** `https://oldumbrel.dorper-mine.ts.net:8443` (the Tailscale
         Serve address from section 4 — use HTTPS even on Windows for consistency).
         *(LAN-only alternative: `http://<umbrel-lan-ip>:5984`.)*
       - **Username:** `admin`
       - **Password:** the password shown in the umbrelOS app settings (section 3).
       - **Database:** any name, e.g. `obsidian`.
     - **Create or connect to database and continue** → **Restart and Initialise
       Server** → read the overwrite warning and confirm (this device is the source of
       truth for a brand-new database).
5. Keep Obsidian open until the LiveSync progress indicators clear. Create a test note
   and let it upload.
6. **Make sure continuous sync is on:** Settings → Self-hosted LiveSync → **Sync
   Settings** → **Synchronization Method / Sync Mode** → select **LiveSync** (real
   time). (After a fresh fetch, sync starts disabled — this step turns it on.)

---

## 6. Install on Android

1. Install **Tailscale** from the Play Store and connect it to your tailnet (so the
   phone can reach `oldumbrel.dorper-mine.ts.net`). Do this **before** Obsidian sync.
2. Install **Obsidian** from the Play Store.
3. **Important:** make your vault available on the phone. Obsidian Android stores vaults
   per-app; either create the vault in Obsidian Android, or (recommended) set up the
   phone as an **additional device** (step 4 below) so it receives the existing vault.
4. Open your vault → **Settings → Community plugins → Turn off restricted mode →
   Browse** → **Self-hosted LiveSync** → **Install** → **Enable**.
5. Click the **Welcome to Self-hosted LiveSync** notice.
6. **Adding a device (recommended):** choose **I am adding a device to an existing
   synchronisation setup**.
   - **Device Setup Method:** **Use a Setup URI (Recommended)**.
   - Paste the **Setup URI** generated by your first device (see section 7) + its
     passphrase → **Test Settings and Continue**.
   - **Restart and Fetch Data** → for a new/empty phone vault choose
     **Overwrite all with remote files**; for extra local files choose
     **Keep local files even if not on remote** (the conservative option).
   - Wait for the fetch to finish.
7. **Turn on continuous sync (required):** Settings → Self-hosted LiveSync →
   **Sync Settings** → **Sync Mode** → select **LiveSync**. (Fetching leaves auto-sync
   disabled; this enables it.)
8. Edit/create a note on the phone and confirm it reaches your other device.

> If you set the phone up as the **first** device instead, follow the manual CouchDB
> path in section 5 but use the HTTPS URL `https://oldumbrel.dorper-mine.ts.net:8443`
> (Android will refuse plain HTTP).

---

## 7. Join more devices with a Setup URI

Once one device is syncing correctly, use it to invite the others (no need to retype
credentials or re-initialise the server):

1. On the working device: **Ctrl/Cmd+P** (command palette) →
   **Self-hosted LiveSync: Copy settings as a new Setup URI**.
2. Enter a **new passphrase** to protect this URI → **OK** → copy the URI.
3. On the new device, run onboarding → **I am adding a device…** → paste the URI +
   passphrase → **Test Settings and Continue** → **Restart and Fetch Data**.

Keep the Setup URI and its passphrase safe; the URI is encrypted but still sensitive.

---

## 8. Keeping notes in sync, "latest edit wins", and backups

- **Continuous sync:** with **Sync Mode = LiveSync**, every edit is pushed/pulled in
  near real time on all devices.
- **Latest edit wins:** single-device edits always propagate as the newest version.
  Simultaneous offline edits of the same note are flagged as a conflict for you to
  resolve rather than silently overwritten.
- **Backup:** the CouchDB database on the Umbrel (under the app's data directory) is a
  complete, current copy of the vault — that's your backup. With **End-to-End
  Encryption** on, that copy is encrypted at rest (only your passphrase can read it).
- **Extra safety (optional):** because the data lives in `${APP_DATA_DIR}/data/couchdb`,
  you can also back up the Umbrel app folder, or use umbrelOS backups, to snapshot the
  whole database.

---

## 9. Troubleshooting

- **Android says it can't connect / blocks the URL:** it must be HTTPS. Use
  `https://oldumbrel.dorper-mine.ts.net:8443` and make sure Tailscale is connected on
  the phone and the `tailscale serve` command is running.
- **"404 Database not found":** the database name in the plugin must match what the
  first device created (e.g. `obsidian`).
- **Slow/stalled first fetch behind a proxy:** if you ever put a reverse proxy in
  front, set `proxy_buffering off` and raise `client_max_body_size` (e.g. 50M).
- **Permission errors on the data dir:** the container runs as `1000:1000` to match
  umbrelOS; if you change the `user:` setting, re-chown the data dir to match.
- **Sync not happening:** confirm **Sync Mode = LiveSync** on every device (fetch
  leaves it off), and that each device's LiveSync is enabled in that vault.
- **Check the server:** open the app in umbrelOS (Fauxton) → log in as `admin` with
  the app password → you should see your database and documents.