# Immich Compose App

Immich in four rootless containers: a self-hosted photo and video library with a web UI, mobile backup, machine learning, PostgreSQL with VectorChord, and Valkey. Uploaded media, generated files and automatic database dumps persist in `DATA_ROOT/library`, the database in `DATA_ROOT/postgres`, caches in `DATA_ROOT/cache` and `DATA_ROOT/model-cache`, and Valkey data in `DATA_ROOT/redis` (`DATA_ROOT` defaults to `./data`). Built for ComposeDeck, published on loopback. Unofficial, no wrappers, no lock-in.

## Access

- UI: <http://localhost:2283> (or your `PORT_UI`)
- Tailscale: <https://immich.<tailnet>.ts.net/> when the Tailscale Service is configured (see Tailscale below)
- Published on `127.0.0.1` only. Phones and other devices need the Tailscale URL or a reverse proxy; the LAN IP is not reachable.
- Uploaded media inside the container: `/data`.
- PostgreSQL inside the container: `/var/lib/postgresql`.
- Server cache and model cache inside the containers: `/cache`.
- Valkey inside the container: `/data`.

## First run

1. Copy the environment template and set a database password:

   ```sh
   cp -n .env.example .env
   openssl rand -hex 16
   ```

   Put the generated value in `DB_PASSWORD`. Use only letters and digits; special characters break the connection string. `DB_PASSWORD` is applied when the database is first created, so set it before the first start. `DATA_ROOT` accepts an absolute host path, or the default `./data` inside this folder. `HOST_UID` and `HOST_GID` must match the account that owns `DATA_ROOT` and the mounted paths.

2. Start it in ComposeDeck, or from this folder:

   ```sh
   podman compose up -d
   ```

   The first start pulls four images. Wait for `immich_postgres` and `immich_server` to become healthy; `podman compose logs -f` shows progress while machine learning downloads models.

3. Open <http://localhost:2283> and click **Getting Started**. The first account created is the administrator.

4. Install the official mobile app (Android or iOS), enter the server URL, sign in, and enable backup. You can also upload from the web UI or the official Immich CLI.

5. Set up backups (see Data). Immich writes daily database dumps to `/data/backups`; back up both the library and the database.

## Clients

- Web: the built-in UI
- iOS: App Store
- Android: Google Play, F-Droid (FUTO), GitHub releases
- CLI: the official `immich` CLI for bulk uploads

## Configuration

`.env` is gitignored; `.env.example` is the template.

| Variable | Default | Purpose |
| --- | --- | --- |
| `DATA_ROOT` | `./data` | Host directory for the library, PostgreSQL, caches and Valkey data. |
| `HOST_UID` | `1000` | Host UID that runs the containers and owns the data directory. |
| `HOST_GID` | `1000` | Host GID for the same account. |
| `DB_PASSWORD` | `postgres` in template | PostgreSQL password; set a random alphanumeric value before first start. |
| `PORT_UI` | `2283` | Host port for the web UI and API, published on loopback. |
| `TZ` | host timezone | Optional timezone for logs, scheduled jobs and EXIF fallback; set in `.env` to override. |

`compose.yaml` runs four services with pinned images:

- `immich-server` — `ghcr.io/immich-app/immich-server:v4.0.1`; web UI, API and background workers. Serves port 2283, stores media in `/data`, uses `/cache` for downloaded data, and reads `/etc/localtime`.
- `immich-machine-learning` — `ghcr.io/immich-app/immich-machine-learning:v4.0.1`; CLIP, facial recognition and OCR jobs. Models cache in `/cache` (`DATA_ROOT/model-cache`). CPU is used by default.
- `redis` — `docker.io/valkey/valkey:9@sha256:3add1a336a920ea54770a001ab6feb3da5fceea96a40373a3a2cd469b815f0b7`; job queue and cache, persisted in `DATA_ROOT/redis`.
- `database` — `ghcr.io/immich-app/postgres:19-vectorchord1.5.0`; PostgreSQL 19 with the VectorChord extension, `POSTGRES_INITDB_ARGS=--data-checksums` and `shm_size: 128mb`. Its cluster uses the PostgreSQL 18+ layout and lives under `/var/lib/postgresql` (`DATA_ROOT/postgres`). Uncomment `DB_STORAGE_TYPE: 'HDD'` when the database is on a spinning disk.

`DB_USERNAME` and `DB_DATABASE_NAME` default to `postgres` and `immich`. Set them in `.env` before the first start only if you need different values.

Hardware acceleration is off by default. For VAAPI or Intel Quick Sync, add `devices: ["/dev/dri:/dev/dri"]` to `immich-server` (transcoding) and/or `immich-machine-learning` (OpenVINO), then choose the backend in the admin settings. NVIDIA and Rockchip need their own device configuration; see the official [hardware transcoding](https://docs.immich.app/features/hardware-transcoding) and [ML hardware acceleration](https://docs.immich.app/features/ml-hardware-acceleration) guides.

To add an existing photo folder without importing it, mount it read-only under `immich-server` (for example `- "/path/to/photos:/external/photos:ro"`), then add `/external/photos` as an import path under **Administration > External Libraries**. Immich still keeps album and face metadata in PostgreSQL.

## Data

- `DATA_ROOT/library` → `/data` — uploaded originals (`upload/` and, with the storage template enabled, `library/`), profile images, thumbnails (`thumbs/`), encoded videos (`encoded-video/`), and automatic database dumps (`backups/`). This is the main media backup. Do not edit these folders directly; Immich tracks file paths in the database.
- `DATA_ROOT/postgres` → `/var/lib/postgresql` — the PostgreSQL cluster (under `19/docker`), holding users, albums, metadata and asset paths. Keep it on local SSD storage, never a network share. Deleting it resets the instance.
- `DATA_ROOT/cache` → `/cache` — downloaded server data cache.
- `DATA_ROOT/model-cache` → `/cache` — downloaded machine learning models.
- `DATA_ROOT/redis` → `/data` — Valkey queue and cache.

Immich writes daily database dumps to `/data/backups` (default keeps 14). The database and media files are both critical: an Immich backup needs the database and the `library`, `upload` and `profile` folders from `DATA_ROOT/library`. Stop `immich-server` while copying both for a consistent backup, or copy the database first and media second. A 3-2-1 backup strategy still applies.

## Security

- The web UI and API are published on `127.0.0.1` only; PostgreSQL and Valkey are not published.
- The first account created is the administrator. Use a strong password and review the admin settings before exposing the instance.
- `DB_PASSWORD` protects the internal PostgreSQL connection; set it to a random alphanumeric value before first start. Anyone with access to the host or containers can still read it.
- Containers run as `HOST_UID:HOST_GID` with `no-new-privileges` and drop `NET_RAW`. Podman's `userns_mode: keep-id` maps container UID 1000 to your host user so bind mounts stay writable; remove `userns_mode` under Docker and make the data directories writable by UID 1000.
- Do not publish the port on all interfaces or forward it from the router. Use Tailscale or a TLS reverse proxy for remote access. `tailscale funnel` exposes the instance to the internet.

## Tailscale

Immich can be published through a Tailscale Service, giving it the stable address `https://immich.<your-tailnet>.ts.net/` with no port or path. This uses the host's Tailscale client and the existing `127.0.0.1:2283` port.

A Tailscale Service host must authenticate with a tagged identity (not a user account) and run Tailscale 1.86 or later. Adding a tag to a node removes the associated user account, so use a server or another node you are comfortable tagging.

1. In the Tailscale admin console, open **Services**, choose **Advertise** → **Define a Service**, and create a service named `immich` with endpoint `tcp:443`. Its CLI name is `svc:immich`.
2. Verify the host is tagged (`sudo tailscale status --json | jq '.Self.Tags'`) and advertise Immich on the service:

   ```sh
   sudo tailscale serve --service=svc:immich --https=443 http://127.0.0.1:2283
   ```

3. Approve the host under **Services** → **svc:immich** → **Service hosts** if it is not auto-approved. If tailnet ACLs restrict access, allow devices to reach `svc:immich` on port 443.
4. Open `https://immich.<your-tailnet>.ts.net` in a browser and use it as the server URL in the mobile app. Replace `2283` if you changed `PORT_UI`. Only devices on the tailnet can connect; no router port forward is needed.

If Immich was previously mounted at a subpath on the host's Tailscale Serve, remove that mount so the Service is the only route:

```sh
sudo tailscale serve --https=443 --set-path=/immich off
```

Tailscale Serve reaches Immich over the host loopback port at the root path, so no reverse proxy or base-path setting is required. Immich does not support being served under a subpath.

`tailscale funnel` gives a public URL, but it exposes the admin UI, API and photo library to the internet. Keep the admin account secure if you use it.

## Troubleshooting

`Permission denied` while writing to `DATA_ROOT/library`, `DATA_ROOT/postgres` or `DATA_ROOT/cache` means `HOST_UID`/`HOST_GID` do not match the folder owner, or Podman's `keep-id` mapping is missing. Run Compose as the folder owner and make sure every mounted data directory is writable by that UID. Under Docker, remove `userns_mode` (Docker rejects Podman's `keep-id` mode) and make the directories writable by UID 1000. The app data mounts already use `:z` for SELinux; for extra bind mounts outside this folder, add `:z` too (for example `"/path/to/photos:/external/photos:ro,z"`).

`password authentication failed for user "postgres"` means `DB_PASSWORD` no longer matches the password stored in the existing database. The database only reads `DB_PASSWORD` when it is first initialized. Restore the original value, or change the password inside PostgreSQL; if the instance has no data yet, remove `DATA_ROOT/postgres` and start again. After editing `.env`, recreate the containers (`podman compose up -d`); a restart alone does not apply environment changes.

The app opens but the database fails or asks to restore after an upgrade: `DATA_ROOT` must point at the directory holding the existing PostgreSQL cluster and the volume must stay mounted at `/var/lib/postgresql` (PostgreSQL 18+ layout). Changing the path starts an empty database.

Machine learning jobs are slow or fail on first use: `immich-machine-learning` downloads models into `DATA_ROOT/model-cache` on first use, and CPU inference needs time and at least 6 GB RAM (8 GB recommended). Check `podman compose logs immich-machine-learning`; hardware acceleration helps on supported GPUs.

`Address already in use` at startup means `PORT_UI` collides with another app. Change it in `.env` and recreate.

A phone cannot reach `http://<host-ip>:2283`: the port is published on `127.0.0.1` only. Use the Tailscale Service or a reverse proxy.

Logs: `podman compose logs -f` (or `podman compose logs -f immich-server`).

## Upgrade

Immich server and mobile apps must be on the same major version; update mobile clients before moving the server to a new major release. Immich does not support downgrading.

Change the pinned `immich-server` and `immich-machine-learning` tags in `compose.yaml` (both `v4.0.1`), then:

```sh
podman compose pull
podman compose up -d --force-recreate
```

If the release notes also require a new `database` image (PostgreSQL or VectorChord), change that pinned tag too. For a PostgreSQL major upgrade or VectorChord upgrade, start the `-upgrade` variant first, let it upgrade the cluster, then switch back to the same tag without `-upgrade`. Back up first: `DATA_ROOT` survives, but database upgrades are one-way. Expect the first start after a major upgrade to run migrations and rebuild indexes. Check the release notes before upgrading.

## Image and credits

Pinned to `ghcr.io/immich-app/immich-server:v4.0.1`, `ghcr.io/immich-app/immich-machine-learning:v4.0.1`, `ghcr.io/immich-app/postgres:19-vectorchord1.5.0` and `docker.io/valkey/valkey:9@sha256:3add1a336a920ea54770a001ab6feb3da5fceea96a40373a3a2cd469b815f0b7`. Immich belongs to the [Immich project](https://github.com/immich-app/immich) and is licensed under the [AGPL-3.0](https://github.com/immich-app/immich/blob/main/LICENSE). Valkey belongs to the [Valkey project](https://github.com/valkey-io/valkey) and is licensed under the [BSD-3-Clause](https://github.com/valkey-io/valkey/blob/unstable/COPYING). This compose app is unofficial and not affiliated with the Immich project. The icon comes from [selfhst/icons](https://github.com/selfhst/icons), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
