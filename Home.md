# sctorznab wiki

**sctorznab** is a Python bridge that exposes:

- a **Torznab** indexer for [Prowlarr](https://prowlarr.com/)
- a **qBittorrent-compatible** download client API for [Sonarr](https://sonarr.tv/)/[Radarr](https://radarr.video/)
- an HLS downloader built on `yt-dlp` and `ffmpeg`

It lets Sonarr/Radarr search and grab releases from a StreamingCommunity-compatible
site as if it were a torrent tracker and a torrent client, while sctorznab actually
downloads the HLS stream in the background and reports progress like a normal
qBittorrent download.

The app runs on FastAPI and listens on port `9118` by default.

## Wiki contents

- **[Getting Started](Getting-Started)** — prerequisites and the fastest path to a running instance
- **[Installation](Installation)** — Docker Compose, pre-built image, and local Python setup, in detail
- **[Configuration](Configuration)** — full reference for every environment variable
- **[Arr Integration](Arr-Integration)** — wiring sctorznab up to Prowlarr and Sonarr/Radarr

## Source & support

- Main repository: [PhantomDave/streaming-community-tornznab](https://github.com/PhantomDave/streaming-community-tornznab)
- [`README.md`](https://github.com/PhantomDave/streaming-community-tornznab/blob/main/README.md) — quick reference (Italian)
- [`ROADMAP.md`](https://github.com/PhantomDave/streaming-community-tornznab/blob/main/ROADMAP.md) — architecture, flows, and project plan
- Found a bug or have a question? [Open an issue](https://github.com/PhantomDave/streaming-community-tornznab/issues)
