# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Infrastructure-as-code for a self-hosted media stack (Jellyfin + *arr). There is no application code, build step, linter, or test suite: the repo is `docker-compose.yml`, a static `caddy/Caddyfile`, a custom `tor/` image, two bash scripts, and docs. Docs and comments are mostly in Spanish (rioplatense); match the surrounding language when editing them.

## Commands

```bash
cp .env.example .env              # first time; .env is gitignored
bash scripts/init-data-dirs.sh    # one-time, idempotent: creates data/{torrents,media}/{movies,series,music}
docker compose up -d
bash scripts/configure-base-urls.sh && docker compose restart   # one-time after first boot
docker compose config             # validate compose + env interpolation
docker compose up -d --force-recreate caddy   # after editing caddy/Caddyfile
docker compose logs -f <service>
```

## Architecture (needs several files to see)

- **Single Caddy entrypoint** (host `8880`→80, `9443`→443; `auto_https off`, HTTP only). Routing is by path prefix to services on the internal Docker network `proxy`.
- **Two routing classes in `caddy/Caddyfile`**:
  - Sonarr, Radarr, Bazarr, Jellyfin, Wizarr use `handle` (prefix **not** stripped); the app itself must serve under its subpath. Sonarr/Radarr/Bazarr/Jellyfin get this from `scripts/configure-base-urls.sh`, which `sed`-edits their config files *inside the containers* (`docker exec`). Wizarr uses `APPLICATION_ROOT=/wizarr` in compose.
  - Jellyseerr (Seerr image) uses `handle_path` (prefix **stripped**) plus a catch-all matcher for root-level asset paths (`/api/*`, `/_next/*`, ...). Adding new root-level routes may collide with that matcher.
- **No-subpath services** are published directly on host ports, bypassing Caddy: qBittorrent `:8080`, Jackett `:9117`, FlareSolverr `:8191`, aMule WebUI `:4711`. Don't try to proxy them under a subpath (documented as unstable).
- **Data layout follows TRaSH Guides** (see `docs/DATA_LAYOUT.md`): Sonarr/Radarr mount all of `${DATA_DIR}` as `/data` so hardlinks/atomic moves work; qBittorrent only mounts `/data/torrents`; Jellyfin/Bazarr only mount `/data/media`. Changing a mount so these no longer share one filesystem root breaks hardlinks.
- **Tor service** (`tor/Dockerfile`, built locally) is a SOCKS5 proxy on `tor:9050` (internal only) used by Sonarr/Radarr (configured in their UI). It needs `tor/torrc` (gitignored, copied from `tor/torrc.example` with real obfs4 bridges); the Dockerfile `COPY torrc` fails without it, so the service sits in the `tor` compose profile and only starts with `docker compose --profile tor up -d --build tor`. Never commit real bridges.
- **aMule** is a deliberate exception to the pipeline: completed downloads land directly in `media/movies` (no *arr renaming). It connects to eD2k servers directly, **not** through Tor: with the proxy on, every server dropped the login ("appears to be full"). The setting lives in the host-side `amule.conf` (`ProxyEnableProxy=0`), which aMule rewrites on shutdown, so stop the container before editing it. Kad is disabled; High ID needs TCP 4662 / UDP 4672 forwarded on the router.

## Config/secrets conventions

- `config/` and `data/` (host paths via `CONFIG_DIR`/`DATA_DIR`, default `./config`, `./data`) and `.env`, `CREDENTIALS.md`, `tor/torrc` are gitignored. `.env` holds `AMULE_GUI_PWD` / `AMULE_WEBUI_PWD` (required, no default) and optionally `STACK_TZ`.
- `caddy/Caddyfile` must stay tracked: it's bind-mounted, and a missing file makes Docker create a directory in its place (404s everywhere).
- PUID/PGID are hardcoded `1000`; TZ for every service comes from `STACK_TZ` in `.env` (default `America/Argentina/Mendoza`).

## Known inconsistencies

- `configure-base-urls.sh` header comments mention Traefik; the proxy is Caddy.
- The compose file mounts `${DATA_DIR}/downloads` into Jackett/aMule, a path outside the TRaSH tree created by `init-data-dirs.sh`.

## Docs

`README.md` (setup, first-run app wiring, troubleshooting), `docs/DATA_LAYOUT.md`, `docs/INDEXERS.md` (Jackett/FlareSolverr/Torznab). The README asks that it be updated whenever services are added or changed.
