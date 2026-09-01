# Installation

There are three ways to run sctorznab. Pick one:

1. **[Docker Compose with the pre-built image](#option-a-docker-compose-with-the-pre-built-image-recommended)** — fastest, no build step, what [Getting Started](Getting-Started) uses
2. **[Docker Compose with a local build](#option-b-docker-compose-with-a-local-build)** — builds the image from source, useful when developing or tracking `main` closely
3. **[Local Python install](#option-c-local-python-install)** — no Docker, runs directly with `uvicorn`

All three need access to a StreamingCommunity-compatible instance and, for the
Docker options, Docker Engine + Compose plugin (or Podman + `podman-compose`)
installed on the host.

---

## Option A: Docker Compose with the pre-built image (recommended)

The image is published to GHCR as `ghcr.io/phantomdave/streaming-community-tornznab`
and built automatically from `main` on every push (see `.github/workflows/publish.yml`
in the repo). Image names are fully qualified, so this also works with Podman.

```bash
cp docker-compose.example.yml docker-compose.yml
# edit the environment variables in docker-compose.yml — see Configuration
docker compose up -d      # Docker
podman-compose up -d      # Podman
```

### Storage layout

This compose file mounts two **named volumes**:

- `sctorznab-db` → `/data/db` (the SQLite database)
- `sctorznab-downloads` → `/data/downloads` (downloaded files)

To point downloads at a specific host path instead — for example the same
library folder Sonarr/Radarr already use, so completed downloads can be
hardlinked instead of copied — set `DOWNLOADS_HOST_PATH` before starting compose:

```bash
DOWNLOADS_HOST_PATH=/mnt/media/downloads docker compose up -d
```

If `DOWNLOADS_HOST_PATH` is unset, the named volume `sctorznab-downloads` is
used instead. `DOWNLOAD_PATH` (an environment variable, not a compose setting)
is the path *inside the container* the app uses to build file paths — leave it
at the default `/data/downloads` unless you also change the container-side
mount point.

### Upgrading from the old single-volume layout

Older versions of `docker-compose.example.yml` mounted a single named volume,
`sctorznab-data:/data`, for both the database and downloads. The current file
uses two separate volumes (`sctorznab-db` and `sctorznab-downloads`).

Docker/Podman will create these two new volumes **empty** — the old
`sctorznab-data` volume is left untouched, but the app can no longer see it,
so your database and previously downloaded files will appear to be gone.

Before running `docker compose up -d` with the new file, copy the data across:

```bash
docker run --rm \
  -v sctorznab-data:/old \
  -v sctorznab-db:/new-db \
  -v sctorznab-downloads:/new-downloads \
  alpine sh -c "cp -a /old/db/. /new-db/ && cp -a /old/downloads/. /new-downloads/"
```

(swap `docker` for `podman` if you're on Podman). If you use the local-build
`docker-compose.yml` with bind mounts (`./data/...`) instead of named volumes,
this doesn't apply — paths on disk are unchanged.

---

## Option B: Docker Compose with a local build

Useful if you want to build from source (e.g. to test an unreleased change).

```bash
docker compose up --build -d
```

This uses the repo's `docker-compose.yml`, which builds from the local
`Dockerfile` (`python:3.13-alpine` + `ffmpeg`) and bind-mounts `./data/db` and
`./data/downloads` on the host instead of using named volumes.

You can also build the image without starting it:

```bash
docker build -t sctorznab .
```

---

## Option C: Local Python install

No containers — runs the app directly with `uvicorn`.

**Requirements:**
- Python `3.13+`
- `ffmpeg` on `PATH` (or set `FFMPEG_PATH` to its location)
- `yt-dlp` (installed automatically as a dependency, or point `YTDLP_PATH` at your own install)

```bash
git clone https://github.com/PhantomDave/streaming-community-tornznab.git
cd streaming-community-tornznab

python3.13 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"

cp .env.example .env
# edit .env — see Configuration

uvicorn app.main:app --host 0.0.0.0 --port 9118
```

`pip install -e ".[dev]"` also installs `pytest`, needed if you want to run the
test suite (see below).

---

## Verifying the install

Regardless of which option you used:

```bash
curl http://localhost:9118/health
curl "http://localhost:9118/torznab/api?t=caps"
```

The `caps` call should return a Torznab capabilities XML document. If it does,
move on to [Arr Integration](Arr-Integration).

## Running the test suite

If you installed locally with the `dev` extra:

```bash
pytest -q
```

Integration tests hit a real StreamingCommunity instance and are excluded from
the default run:

```bash
RUN_INTEGRATION_TESTS=1 \
SC_INTEGRATION_BASE_URL=https://streamingcommunityz.studio \
pytest -q -m integration
```
