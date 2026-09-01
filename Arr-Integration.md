# Arr Integration

Once sctorznab is running and `/health` and `/torznab/api?t=caps` both respond
(see [Getting Started](Getting-Started)), wire it into Prowlarr and Sonarr/Radarr.

sctorznab plays two roles at once:

- a **Torznab indexer**, so Prowlarr can search it like a tracker
- a **qBittorrent-compatible client**, so Sonarr/Radarr can send it grabs and
  poll download progress, even though it's actually downloading an HLS stream
  in the background

## Prowlarr

Add an indexer:

1. **Settings → Indexers → Add Indexer**
2. Choose **Generic Torznab** (under the "Torznab" category, not a named site)
3. Fill in:
   - **URL**: `http://<host>:9118/torznab/api`
   - **API Key**: your `TORZNAB_API_KEY` value
4. Test and save.

If Prowlarr is itself in Docker on a different network/host than sctorznab,
use whatever address Prowlarr can actually reach (container name, host IP,
etc.) — not `localhost`.

## Sonarr / Radarr

Add sctorznab as a download client:

1. **Settings → Download Clients → Add → qBittorrent**
2. Fill in:
   - **Host**: `<host>` (same reachability caveat as above)
   - **Port**: `9118`
   - **Username** / **Password**: your `QBIT_USERNAME` / `QBIT_PASSWORD`
   - **Category**: `sonarr` for Sonarr, `radarr` for Radarr

Sonarr/Radarr talk to sctorznab exactly as they would a real qBittorrent
instance — no special "compatibility mode" to enable.

## Connecting indexer to client

In Prowlarr, once both the indexer and the app (Sonarr/Radarr) are configured
under **Settings → Apps**, sync the indexer to the app as usual — no
sctorznab-specific steps are needed there.

## Sanity check

After both are wired up:

1. Trigger a manual search in Sonarr/Radarr for something you expect
   sctorznab to find.
2. Confirm a release from sctorznab shows up in the results and can be grabbed.
3. Check the download shows progress in Sonarr/Radarr's Activity/Queue tab —
   this confirms the qBittorrent-compatible polling is working, not just search.

If search works but grabbing doesn't show progress, double-check
`QBIT_USERNAME`/`QBIT_PASSWORD` match on both sides and that `PUBLIC_URL` is
set correctly (used to build links sctorznab hands back to the *arr apps).

## Downloads landing in your library

If you want completed downloads to be **hardlinked** into your existing
Sonarr/Radarr library instead of copied, point sctorznab's downloads volume at
the same host path your library already uses — see the `DOWNLOADS_HOST_PATH`
section in [Installation](Installation#option-a-docker-compose-with-the-pre-built-image-recommended).
