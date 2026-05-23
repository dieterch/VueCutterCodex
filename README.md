# VueCutter Docker Setup

This repository currently runs VueCutter as a Docker stack with:

- frontend on host port `8200`
- backend API on host port `5200`
- Redis + worker in the same Compose stack

## Default Installation Model

The default and recommended installation model is again the simple one:

- install Docker
- provide SMB credentials on the host under `/etc/smbcredentials`
- start the Docker stack

The backend and worker mount the needed NAS share themselves based on the currently selected movie or episode. You do **not** need to pre-mount every Plex share on the host.

Host-mounted media remains possible as an advanced optional mode, but it is no longer the default setup.

## Current Operating Model

The current deployment model is mixed:

- `plex1`: SMB mode
- `plex2` (Homelab Plex): host mode via `/mnt/media`
- `plex3`: SMB mode

This is the configuration the current code and example files are meant to reflect.

## 1. Install Docker

Make sure Docker and Docker Compose work on the host.

Quick check:

```bash
docker run hello-world
docker compose version
```

## 2. Install CIFS support on the host

The containers use the host kernel for CIFS mounts, so install `cifs-utils` on the host:

```bash
sudo apt update
sudo apt install -y cifs-utils
```

## 3. Create SMB credentials

Create the credentials path used by the app:

```bash
sudo mkdir -p /etc/smbcredentials
sudo nano /etc/smbcredentials/vuecutter
```

Content:

```ini
username=YOUR_SMB_USER
password=YOUR_SMB_PASSWORD
domain=WORKGROUP
```

Then secure it:

```bash
sudo chmod 600 /etc/smbcredentials/vuecutter
```

If your NAS does not require a domain, omit the `domain=` line.

Important:

- the Docker stack mounts the host file `/etc/smbcredentials/vuecutter` into the container as `/etc/smbcredentials`
- the current backend code mounts shares with `credentials=/etc/smbcredentials`
- if you want to keep the current code unchanged, the host credentials file should therefore exist exactly at `/etc/smbcredentials/vuecutter`

## 4. Prepare `.env`

Create the local env file:

```bash
cp .env.example .env
cp VueCutter/servers.example.json VueCutter/servers.json
```

Edit `.env` and set at least:

```bash
VUECUTTER_FRONTEND_PORT=8200
VUECUTTER_BACKEND_PORT=5200
VUECUTTER_REDIS_PORT=6379

REDIS_PASSWORD=change-me
HOST_CONFIG_PATH=./VueCutter/config.toml
HOST_SERVERS_PATH=./VueCutter/servers.json
```

`HOST_SERVERS_PATH` should point to your local, untracked server inventory file. The repo now ships [`VueCutter/servers.example.json`](/home/developer/projects/VueCutterCodex/VueCutter/servers.example.json) as a template, and `VueCutter/servers.json` is ignored by Git.

VueCutter also creates a local runtime cache file:

- `VueCutter/server-status.json`

This file stores the last known online/offline state of each Plex server so the UI can start quickly after a restart. It is generated automatically and is ignored by Git.

Edit `VueCutter/servers.json` and configure your Plex servers there:

```json
[
  {
    "id": "plex1",
    "name": "Main Plex",
    "url": "http://192.168.15.10:32400",
    "token": "replace-me",
    "fileserver": "192.168.15.10",
    "media_root": ""
  },
  {
    "id": "plex2",
    "name": "Homelab Plex",
    "url": "http://192.168.15.95:32400",
    "token": "replace-me-too",
    "fileserver": "192.168.15.95",
    "media_root": "/mnt/media"
  },
  {
    "id": "plex3",
    "name": "Third Plex",
    "url": "http://192.168.15.191:32400",
    "token": "replace-me-three",
    "fileserver": "replace-with-third-smb-host",
    "media_root": ""
  }
]
```

Notes:

- each Plex server needs its own Plex token
- all SMB-backed servers can reuse the same SMB credentials file under `/etc/smbcredentials`
- only `plex2` is currently intended to run in host mode
- the third server at `192.168.15.191:32400` can therefore use the same credentials, but it still needs its own `fileserver` value for the SMB host
- all servers are expected to expose the same share structure, even if the SMB host differs

For the default SMB-in-container mode, leave `media_root` empty:

```json
"media_root": ""
```

That keeps `CutterInterface.mount()` active for that server.

## 5. Start the stack

```bash
cd /home/developer/projects/VueCutterCodex
docker compose -f docker-compose.yml down
docker compose -f docker-compose.yml up --build
```

The backend and worker run in privileged containers so they can perform CIFS mounts inside the container.

## 6. Verify the services

Frontend:

```bash
curl -i http://127.0.0.1:8200/
```

Backend API:

```bash
curl -i http://127.0.0.1:5200/
curl -i http://127.0.0.1:5200/api/selection
```

Expected:

- `8200` serves the Nuxt frontend
- `5200/` returns backend JSON status
- `5200/api/selection` returns Plex selection JSON
- if multiple servers are configured, the frontend shows a server picker and keeps sleeping servers visible but disabled

## 6a. Fast startup and server status refresh

VueCutter now uses a cached server-status bootstrap:

- on backend startup, it reads the last known server states from `VueCutter/server-status.json`
- the first UI load uses that cached snapshot instead of waiting for a full live probe of every Plex server
- a background refresh starts immediately after boot and updates the server states shortly afterwards

Frontend behavior:

- a cached server state is shown as `cached` in the server dropdown
- while a refresh is running, the dropdown shows `refreshing`
- once the background refresh finishes, the cached marker disappears and the live state is shown

Manual refresh:

- next to the server dropdown there is a refresh icon button
- this triggers a full rescan of all configured Plex servers
- use this if a sleeping or offline server has just come online and you do not want to wait for the next automatic refresh cycle

Important:

- cached startup state is only for faster bootstrap
- when you actively select a server, VueCutter still performs a live check for that target server before using it
- frame preview, timeline, cut, and analysis still require the server to be truly reachable

## 7. How SMB mounting works now

Plex provides file paths like:

```text
/share/plexrecords/Emma (2020)/Emma (2020).ts
```

At runtime, the backend extracts the share name from the Plex path:

```text
plexrecords
```

Then it mounts the corresponding NAS share:

```text
//<fileserver>/plexrecords
```

to the internal mount point:

```text
/app/dplexapi/mnt/
```

This is done on demand by the backend when you request:

- frame preview
- timeline
- cut info
- cutting

So installation does not require one mountpoint per share on the host.

### SMB write permissions for cutting

Frame preview only needs read access. Cutting needs write access in the movie directory because the worker creates temporary files such as `part0.ts` in the source folder during split/join.

For SMB-backed servers such as `plex1` and `plex3`, this means:

- the mounted share must be writable from inside the `worker` container
- the SMB login used in `/etc/smbcredentials/vuecutter` must have effective write access to the movie directory
- if Samba exports the media share, its effective write identity should match the Plex-owned filesystem layout

The current working model for `plex3` is to configure Samba so SMB writes run as Plex, for example:

```ini
force user = plex
force group = plex
read only = no
```

If preview works but cut fails with `Permission denied` or ffmpeg cannot create `part0.ts`, check the share permissions first.

## 8. Behavior when the NAS is offline

Current intended behavior:

- the frontend still loads
- the server picker still loads from cached status if available
- Plex selection and movie metadata still load
- frame/timeline/cut operations fail fast
- the frontend shows a media unavailable warning

If the NAS is offline, frame requests should now return a clear error instead of hanging forever.

Example:

```bash
curl -i -X POST http://127.0.0.1:8200/api/frame \
  -H 'Content-Type: application/json' \
  -d '{"movie_name":"Emma","pos_time":"00:00:00"}'
```

Expected:

- with NAS available and mountable: `200 OK`
- with NAS unavailable: `503 Service Unavailable`

## 9. Optional advanced mode: host-mounted media

If you explicitly want host-managed mounts instead of container-managed SMB mounting, you can still do that later.

In that case:

- mount the NAS shares on the host yourself
- set `media_root` in the matching `servers.json` entry to the mounted path, for example `/media` or `/mnt/media`
- bind the host media root into the containers again

This mode is more infrastructure-heavy and is not the recommended default for your environment.

For the current setup, only `plex2` should use host mode, with `media_root` set to `/mnt/media`.

## 10. Troubleshooting

### Backend root works but preview fails

Check:

```bash
curl -i http://127.0.0.1:5200/api/selection
curl -i http://127.0.0.1:5200/api/movie
curl -i -X POST http://127.0.0.1:8200/api/frame \
  -H 'Content-Type: application/json' \
  -d '{"movie_name":"Emma","pos_time":"00:00:00"}'
```

If selection/movie work but frame returns `503`, then:

- Plex is reachable
- NAS media is not reachable or mountable

### SMB credentials are wrong or missing

The mount inside the backend container will fail.

Check backend logs:

```bash
docker compose -f docker-compose.yml logs --tail=150 backend
```

### Preview works but cut fails on an SMB-backed server

This usually means the share is mounted and readable, but not writable from the `worker` container.

Check inside the worker container:

```bash
docker compose exec worker sh
ls -la /app/dplexapi/mnt
touch "/app/dplexapi/mnt/<path-to-movie-folder>/codex-write-test.tmp"
```

If `touch` fails with `Permission denied`, fix the Samba/filesystem write model on the server that exports the share.

### Frontend works on `8200`, backend on `5200`

That is expected:

- `8200` is the UI
- `5200` is the API

Opening `5200/api/...` in the browser is fine for diagnostics, but normal use should go through `8200`.
