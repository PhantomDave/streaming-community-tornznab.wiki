# Getting Started

This page gets you from zero to a running sctorznab instance you can point
Prowlarr and Sonarr/Radarr at. For every configuration knob in detail, see
[Configuration](Configuration). For deeper install options (local Python,
building the image yourself), see [Installation](Installation).

## What you need

| Requirement | Notes |
|---|---|
| Docker + Docker Compose (recommended), **or** Python 3.13+ and `ffmpeg` | Docker is the simplest path and is what this page uses |
| Access to a StreamingCommunity-compatible site | You'll set its base URL as `SC_BASE_URL` |
| A reachable host/port for Prowlarr and Sonarr/Radarr to call back into sctorznab | Used as `PUBLIC_URL` |

sctorznab listens on port `9118` by default.

## 1. Get the compose file

```bash
mkdir sctorznab && cd sctorznab
curl -O https://raw.githubusercontent.com/PhantomDave/streaming-community-tornznab/main/docker-compose.example.yml
mv docker-compose.example.yml docker-compose.yml
```

This uses the pre-built image published to GHCR (`ghcr.io/phantomdave/streaming-community-tornznab`),
so there's nothing to build locally.

## 2. Set the required environment variables

Open `docker-compose.yml` and set at least:

- `SC_BASE_URL` — base URL of the StreamingCommunity-compatible instance
- `PUBLIC_URL` — URL sctorznab is reachable at from Prowlarr/Sonarr/Radarr, e.g. `http://<host>:9118`
- `TORZNAB_API_KEY` — pick a random string, this is the API key Prowlarr will use
- `QBIT_USERNAME` / `QBIT_PASSWORD` — credentials Sonarr/Radarr will use to talk to the fake qBittorrent client
- `DOWNLOAD_PATH` — leave as `/data/downloads` unless you changed the volume mount

See [Configuration](Configuration) for the full list, including optional tuning
like preferred quality/audio and FlareSolverr for Cloudflare-protected sources.

## 3. Start it

```bash
docker compose up -d
```

## 4. Verify it's up

```bash
curl http://localhost:9118/health
curl "http://localhost:9118/torznab/api?t=caps"
```

The second command should return a Torznab capabilities XML document. If both
respond, sctorznab is ready to be wired into your stack.

## 5. Connect Prowlarr and Sonarr/Radarr

Head to [Arr Integration](Arr-Integration) for the exact fields to fill in on
each app's side.

## Updating later

```bash
docker compose pull
docker compose up -d
```

If you're upgrading from a version that used a single combined `sctorznab-data`
volume, read the migration note in [Installation](Installation#upgrading-from-the-old-single-volume-layout)
before pulling — it walks through copying your existing DB and downloads into
the new split volumes so nothing appears to have vanished.
