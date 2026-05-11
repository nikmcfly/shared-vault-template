# Self-hosted LiveSync setup

A step-by-step guide for running your own Obsidian sync backend on a small VPS using CouchDB + Caddy. End-to-end encrypted, real-time sync between any number of devices, no monthly fee, your data on hardware you control.

Assumes:
- A VPS you own (Hetzner CX11 / similar — fine on 4 GB RAM)
- A domain with editable DNS
- Docker installed
- Basic command-line familiarity

## Architecture

```
Device A (Obsidian)──┐
                      ├──HTTPS──→ Caddy ──→ CouchDB
Device B (Obsidian)──┘                       (encrypted blobs)
```

Obsidian on each device encrypts notes end-to-end before sending. CouchDB only ever stores encrypted blobs. The server cannot read your notes even if it's compromised.

## Step 1: DNS

Add an A record pointing at your VPS:
```
sync.yourdomain.com → YOUR_VPS_IP
```

Wait a few minutes for propagation.

## Step 2: SSH in

```bash
ssh root@your-vps
```

## Step 3: CouchDB config

```bash
mkdir -p /opt/obsidian-sync/couchdb-data
mkdir -p /opt/obsidian-sync/couchdb-config

cat > /opt/obsidian-sync/couchdb-config/local.ini << 'EOF'
[couchdb]
single_node=true
max_document_size = 50000000

[chttpd]
require_valid_user = true
max_http_request_size = 4294967296
enable_cors = true

[chttpd_auth]
require_valid_user = true

[httpd]
WWW-Authenticate = Basic realm="couchdb"
bind_address = 0.0.0.0

[cors]
origins = app://obsidian.md, capacitor://localhost, http://localhost
credentials = true
headers = accept, authorization, content-type, origin, referer
methods = GET, PUT, POST, HEAD, DELETE
max_age = 3600
EOF
```

What's here:
- `single_node=true` — no clustering, single server
- CORS allows Obsidian desktop and mobile
- `max_document_size = 50 MB` — fits notes with attachments
- Authentication required for everything

## Step 4: Run CouchDB

```bash
docker run -d --name obsidian-couchdb \
  --restart unless-stopped \
  -e COUCHDB_USER=your_user \
  -e COUCHDB_PASSWORD=strong_random_password \
  -v /opt/obsidian-sync/couchdb-data:/opt/couchdb/data \
  -v /opt/obsidian-sync/couchdb-config/local.ini:/opt/couchdb/etc/local.d/local.ini \
  -p 127.0.0.1:5984:5984 \
  couchdb:3
```

Note the `127.0.0.1:5984:5984` — CouchDB binds only to localhost. All external traffic must go through Caddy. Never expose port 5984 to the internet directly.

## Step 5: Caddy reverse proxy

If you already run Caddy, add this block to your Caddyfile:

```
sync.yourdomain.com {
    reverse_proxy obsidian-couchdb:5984
}
```

Make sure the CouchDB container shares a Docker network with Caddy:

```bash
docker network connect <your-caddy-network> obsidian-couchdb
```

Reload Caddy:
```bash
docker exec caddy caddy reload --config /etc/caddy/Caddyfile
```

Caddy will provision a Let's Encrypt cert automatically. Wait ~30 seconds for the cert to issue.

If you don't already run Caddy: install it via Docker, point it at this config, and you're done in another five minutes.

## Step 6: Verify

```bash
curl https://sync.yourdomain.com
```

Should return:
```json
{"couchdb":"Welcome","version":"3.x.x", ...}
```

If you get an error: check `docker logs obsidian-couchdb` and `docker logs caddy`.

## Step 7: Initialize CouchDB system databases

```bash
curl -X PUT https://USER:PASS@sync.yourdomain.com/_users
curl -X PUT https://USER:PASS@sync.yourdomain.com/_replicator
curl -X PUT https://USER:PASS@sync.yourdomain.com/_global_changes
```

Each should return `{"ok":true}`.

## Step 8: Install the Obsidian plugin

On each device:
1. Settings → Community plugins → Browse
2. Find **Self-hosted LiveSync**
3. Install → Enable

## Step 9: Configure the first device

In Self-hosted LiveSync settings → Remote Configuration:
- URI: `https://sync.yourdomain.com`
- Username: `your_user`
- Password: `your_password`
- Database name: `our-vault` (or any name)

Click **Test Connection**. Then **Check and Fix** to provision the database.

## Step 10: Enable end-to-end encryption

In plugin settings → Encryption:
- Enable End-to-End Encryption
- Set a passphrase **different** from your CouchDB password
- Save this passphrase somewhere safe — you'll need it on every new device

After encryption is on, CouchDB only stores encrypted blobs. Even root access to the server doesn't reveal note contents.

## Step 11: Pair the second device

The smart way: don't re-type the config.

1. On device A: Self-hosted LiveSync settings → **Copy Setup URI**
2. Set a temporary passphrase to protect the URI in transit
3. Send the URI to device B (Telegram, iMessage, AirDrop — anything)
4. On device B: install the plugin, paste the URI, enter the transit passphrase
5. Separately enter the E2EE passphrase from Step 10

Both devices now sync in real time.

## Sync modes

Per device, in plugin settings:
- **Desktops:** LiveSync (real-time, deltas pushed instantly on every keystroke)
- **Mobile:** Periodic Sync at 30s (easier on battery)

## Backups

CouchDB data lives in `/opt/obsidian-sync/couchdb-data`. Add to your nightly backup script:

```bash
#!/bin/bash
# /etc/cron.daily/obsidian-vault-backup
tar -czf /backups/obsidian-$(date +%Y%m%d).tar.gz /opt/obsidian-sync/couchdb-data
# Optional: ship to off-site storage
# rclone copy /backups/obsidian-$(date +%Y%m%d).tar.gz remote:obsidian-backups/
```

Or use CouchDB's replication API to mirror to a second database in-place:

```bash
curl -X POST https://USER:PASS@sync.yourdomain.com/_replicate \
  -H "Content-Type: application/json" \
  -d '{"source":"our-vault","target":"our-vault-backup","create_target":true}'
```

**Set up backups on day one.** I waited three weeks. Nothing went wrong, but if it had, we'd have lost everything.

## Firewall

```bash
ufw allow 22/tcp   # SSH
ufw allow 80/tcp   # HTTP for Let's Encrypt
ufw allow 443/tcp  # HTTPS
ufw enable
```

Or use your provider's firewall panel (Hetzner Cloud Firewall, etc.) — filtering at the provider edge is cleaner than UFW.

## What we learned the hard way

**Don't put anything but notes in your vault folder.** LiveSync syncs everything. We tried using the vault directory as a workspace for a small dev project once; `npm install` dropped hundreds of MB of `node_modules`, sync choked, the database corrupted, and we had to wipe and re-pair every client.

Keep code in `~/Code/`. Keep large media (raw video, audio masters, photo archives) in a separate folder synced by something else (Syncthing, rsync, etc.).

The `.gitignore` in this template blocks the most common offenders, but `.gitignore` is for git, not for LiveSync. The plugin has its own **Ignore patterns** setting. Use it. Add `node_modules/`, `.venv/`, `dist/`, `build/`, `*.log` there too.

## Troubleshooting

**"Test Connection fails on iPhone"** — usually HTTPS or DNS. Check:
- DNS A record points at the right IP
- Caddy issued the cert (`docker logs caddy`)
- Ports 80 and 443 are open

**"Sync is slow"** — first sync of a large vault takes 10-30 minutes. After that, only deltas move and it's near-instant.

**"Conflict notifications"** — LiveSync usually resolves automatically. If it surfaces a conflict, pick the version you want and continue. If conflicts are frequent: stop both editing the same file at the same time.

**"CouchDB container won't start"** — check `docker logs obsidian-couchdb`. Most common cause: wrong permissions on the data directory.

## Updating CouchDB

```bash
docker pull couchdb:3
docker stop obsidian-couchdb && docker rm obsidian-couchdb
# Re-run the docker command from Step 4
docker network connect <your-caddy-network> obsidian-couchdb
```

Data in `/opt/obsidian-sync/couchdb-data` persists across container restarts.

## Sources

- Plugin repo: https://github.com/vrtmrz/obsidian-livesync
- Official setup guide: https://github.com/vrtmrz/obsidian-livesync/blob/main/docs/setup_own_server.md
- CouchDB documentation: https://docs.couchdb.org/
