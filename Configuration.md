# Configuration

sctorznab is configured entirely through environment variables. Locally these
are read from a `.env` file (copy `.env.example` to start); in Docker Compose
they're set directly in `docker-compose.yml` (see `docker-compose.example.yml`
for a filled-in template).

## Required

These have no safe default for a real deployment — set them explicitly.

| Variable | Description |
|---|---|
| `SC_BASE_URL` | Base URL of the StreamingCommunity-compatible instance to search/scrape. No default — the app expects this to be set. |
| `PUBLIC_URL` | URL sctorznab is reachable at from Prowlarr/Sonarr/Radarr (e.g. `http://192.168.1.10:9118`). Default `http://localhost:9118` only works if everything runs on the same host. |
| `TORZNAB_API_KEY` | API key Prowlarr must send. **Set this explicitly** — if left unset, a random key is generated at startup and changes every restart, breaking Prowlarr's saved config. |
| `QBIT_USERNAME` / `QBIT_PASSWORD` | Credentials the fake qBittorrent client accepts from Sonarr/Radarr. Defaults (`admin` / `adminadmin`) work but should be changed if the instance is reachable beyond your own network. |
| `DOWNLOAD_PATH` | Path *inside the container/host* where downloaded files are written. Default `/data/downloads`. Only change this if you also change the volume mount point — see [Installation](Installation). |
| `DB_PATH` | Path to the SQLite database file. Default `/data/db/sctorznab.db`. |

## Network & server

| Variable | Default | Description |
|---|---|---|
| `HOST` | `0.0.0.0` | Interface uvicorn binds to. |
| `PORT` | `9118` | Port uvicorn listens on. |
| `LOG_LEVEL` | `INFO` | Log verbosity (standard Python logging levels). |
| `USER_AGENT` | a recent desktop Chrome UA | Sent on requests to the StreamingCommunity instance. |
| `REQUEST_TIMEOUT` | `20` | Timeout (seconds) for outbound HTTP requests. |
| `MAX_RETRIES` | `2` | Retry count for failed outbound requests. |

## Search & release behavior

| Variable | Default | Description |
|---|---|---|
| `QUALITIES` | `1080,720,480` | Comma-separated list of qualities to expose as separate releases, in preference order. |
| `PREFERRED_AUDIO` | `ita,eng` | Comma-separated preferred audio languages, in preference order. |
| `RELEASE_GROUP` | `SC` | Tag used in generated release names. |
| `TMDB_API_KEY` | *(empty)* | Optional TMDB API key, used to enrich title matching. Leave empty to disable. |
| `SC_LOCALE` | `it` | Locale used when querying the StreamingCommunity instance. |
| `PLAYLIST_CACHE_TTL` | `21600` (6h) | Seconds an HLS playlist is cached for. |
| `TITLE_CACHE_TTL` | `3600` (1h) | Seconds title/search metadata is cached for. |

## Downloads

| Variable | Default | Description |
|---|---|---|
| `MAX_CONCURRENT_DOWNLOADS` | `2` | Number of HLS downloads processed in parallel. |
| `DOWNLOAD_STALL_TIMEOUT` | `180` | Seconds without progress before a download is considered stalled and retried/recovered. |
| `YTDLP_PATH` | `yt-dlp` | Path to the `yt-dlp` executable. Override if it's not on `PATH`. |
| `FFMPEG_PATH` | `ffmpeg` | Path to the `ffmpeg` executable. Override if it's not on `PATH`. |

## Cloudflare bypass (optional)

Some StreamingCommunity-compatible sources front their `vixcloud.co` playlist/stream
requests with a Cloudflare challenge that blocks plain HTTP requests. If you hit
that, run a [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) instance
(included, commented out, in both compose files) and point sctorznab at it:

| Variable | Default | Description |
|---|---|---|
| `FLARESOLVERR_URL` | *(empty, disabled)* | URL of a FlareSolverr instance, e.g. `http://flaresolverr:8191` in Compose or `http://localhost:8191` locally. |
| `FLARESOLVERR_TIMEOUT_MS` | `60000` | Timeout in milliseconds for FlareSolverr challenge-solving requests. |

Leave `FLARESOLVERR_URL` empty if you don't need it — it's off by default.

## Where these are defined

The authoritative list lives in [`app/config.py`](https://github.com/PhantomDave/streaming-community-tornznab/blob/main/app/config.py)
in the repo — check there if a variable here looks out of date.
