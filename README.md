# TechniMapper: HDHomeRun Tuner Emulation for TechniSat Receivers

Turns the live TV channel list of a TechniSat receiver into a stable **HDHomeRun network tuner** for **Plex** and **Jellyfin**. The same channels are also available as an optional M3U8 playlist.

## Contents

- [The Problem: Stream Instability](#the-problem-stream-instability)
- [The Solution: TechniMapper](#the-solution-technimapper)
- [Compatibility Note](#compatibility-note)
- [Prerequisites](#prerequisites)
- [Quick Start & Deployment](#quick-start--deployment)
- [Configuration](#configuration)
- [HDHomeRun Emulation (Plex / Jellyfin)](#hdhomerun-emulation-plex--jellyfin)
- [Optional M3U8 Playlist](#optional-m3u8-playlist)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Development](#development)
- [Third-party fonts](#third-party-fonts)
- [License](#license)

## The Problem: Stream Instability

TechniSat receivers frequently change internal stream URLs and session parameters due to channel rescans, background updates, or reboots. Linking these raw URLs directly into a media center causes constant breakage, as the streams become dead ends as soon as the receiver refreshes its internal state.

## The Solution: TechniMapper

TechniMapper acts as an abstraction layer to ensure your configuration remains stable:

- **HDHomeRun Emulation:** Plex and Jellyfin use TechniMapper directly as a network tuner below `/hdhr`, no M3U8 file needed (see [below](#hdhomerun-emulation-plex--jellyfin)). The tuner name is built automatically from the detected receiver, e.g. `TechniSat DIGIT ISIO STC`.
- **Dynamic Synchronization:** A background cron engine crawls the receiver’s shifting UPnP structure to fetch the latest, valid stream URLs.
- **Static Mapping:** Maps volatile URLs to permanent, custom Channel IDs defined via the Web UI. The ID becomes the channel number.
- **Automated List Fetching:** Selecting a different target channel list automatically triggers an immediate _Apply & Fetch_ cycle.
- **Smart Parsing:** One-click extraction automatically parses channel numbers from channel names.
- **Safe by Default:** If the receiver is unreachable (e.g. in standby), the **last known channel list** keeps being served. Strict input validation, optional Basic Auth, health endpoint, non-root container, signed multi-arch images.
- **Optional M3U8 Playlist:** The same mapped channels are available at `/playlist.m3u8` for players such as VLC (see [below](#optional-m3u8-playlist)).

## Compatibility Note

TechniMapper is specifically developed and tested for the TechniSat DIGIT ISIO STC.

✅ **Supported:** DIGIT ISIO S / S1 / S2, DIGIT ISIO STC

❌ **Not Supported:** DIGIPLUS UHD S2, DIGIT ISIO S3, and newer

_Note: Models not listed as supported may use different SOAP service structures which are not currently implemented._

![TechniMapper Web UI](docs/images/screenshot.png)

## Prerequisites

⚠️ **Crucial Step:** Before running this tool, you **must have a valid, fully configured TV channel list** set up directly on your receiver (specifically tested on the _TechniSat DIGIT ISIO STC_). If no internal channel list exists on the hardware, the UPnP directory tree will remain empty, and the mapper won't be able to discover any streams.

The receiver must be reachable from the container via a **private IPv4 address** (10.x, 172.16–31.x, 192.168.x). For VPN/CGNAT setups set `ALLOW_NON_PRIVATE_IP=true`.

![TechniMapper streams played in VLC](docs/images/screenshot_vlc.png)

## Quick Start & Deployment

The container runs as the unprivileged user `node` (**UID 1000**). The examples below store `/app/data` in a **named volume**; Docker gives it the correct permissions automatically, so no setup is needed.

If you prefer a **bind mount** (e.g. `./data:/app/data`), the directory must be writable for that user. Otherwise the container restarts in a loop (Portainer shows no IP and no ports) and the log says _"Data directory ... is not writable"_:

```bash
mkdir -p data && chown -R 1000:1000 data
```

### Which port?

TechniMapper listens on port **9191** by default (`PORT`), and the examples publish it unchanged (`9191:9191`). The Web UI and all endpoints are then reachable at `http://<YOUR-SERVER-IP>:9191`. Enter the port you publish in Plex and Jellyfin. If you change `PORT`, change the port mapping and the address in your media center accordingly.

### Option A: Docker Compose (Recommended)

```yaml
services:
    technimapper-m3u-proxy:
        image: ghcr.io/danielfranze/technimapper-m3u-proxy:latest
        container_name: technimapper-m3u-proxy
        ports:
            - "9191:9191"
        volumes:
            - technimapper-data:/app/data
            - /etc/localtime:/etc/localtime:ro
        environment:
            - TZ=Europe/Berlin
            # - HDHR_FRIENDLY_NAME=Living Room
            # - ADMIN_USER=admin
            # - ADMIN_PASSWORD=change-me
        read_only: true
        tmpfs:
            - /tmp
        cap_drop:
            - ALL
        security_opt:
            - no-new-privileges:true
        restart: unless-stopped

volumes:
    technimapper-data:
```

`latest` always points to the newest stable release (pre-releases such as `2.0.0-rc.6` never move `latest`, `2` or `2.0`; use their exact tag to test them). If you need reproducible deployments, pin a version tag instead, e.g. `ghcr.io/danielfranze/technimapper-m3u-proxy:2.0.2`.

The repository also ships a ready-to-use `docker-compose.yml` (builds locally with `build: .`).

### Option B: Portainer Stack

1. Open your **Portainer** dashboard → **Stacks** → **Add stack**.
2. Give it a name (e.g., `technimapper-m3u-proxy`).
3. Select the **Web editor** and paste the Compose snippet from Option A.
4. The snippet uses a **named volume** (`technimapper-data:/app/data`), which works in Portainer without any permission setup. Avoid relative bind mounts such as `./data` there: Docker creates them as `root` and the container cannot write to them. If you want a bind mount, use an **absolute host path** and run `chown -R 1000:1000 <path>` once.

### Option C: Docker CLI

```bash
docker run -d \
  -p 9191:9191 \
  --name technimapper-m3u-proxy \
  -v technimapper-data:/app/data \
  -v /etc/localtime:/etc/localtime:ro \
  -e TZ=Europe/Berlin \
  --restart unless-stopped \
  ghcr.io/danielfranze/technimapper-m3u-proxy:latest
```

### Updating to a new release

Your settings and mapping live in the volume and survive updates.

- **Portainer:** _Stacks_ → your stack → **Update the stack** with **Re-pull image** enabled.
- **Docker Compose:** `docker compose pull && docker compose up -d`
- **Docker CLI:** `docker pull ghcr.io/danielfranze/technimapper-m3u-proxy:latest`, then remove the container (`docker rm -f technimapper-m3u-proxy`) and run the command from Option C again.

Check the [CHANGELOG](CHANGELOG.md) for breaking changes before you update.

### Upgrading from 1.6.x or older: new default port

The server now listens on port **9191** by default (it was 3000), and the examples use `9191:9191`. If your stack still publishes `3000:3000` and you do not set `PORT`, the container is no longer reachable on that port after the update. Either change the mapping to `9191:9191` (and use `http://<server>:9191` from now on) or keep your old port by setting the environment variable `PORT=3000`.

### Upgrading from 1.3.x or older

1. Stop the container.
2. If you used a **single-file mount** (`./mapping.json:/app/data/mapping.json`), move the file into a directory: `mkdir -p data && mv mapping.json data/`.
3. Either keep the bind mount and run `chown -R 1000:1000 data`, or switch to a named volume as in Option A (then re-import your settings with **Export**/**Import** in the UI).
4. Start the new version.
5. Check the logs: invalid persisted values (e.g. a broken cron expression) are repaired automatically and reported as warnings.

Read the [CHANGELOG](CHANGELOG.md) for all breaking changes.

## Configuration

Everything related to the receiver (IP, port, cron schedule, channel list, mapping) is configured in the Web UI at `http://<YOUR-SERVER-IP>:9191`. A sync interval of `*/5 * * * *` (the default) keeps the stream URLs fresh without stressing the receiver. Runtime behavior is controlled via environment variables; `.env.example` lists every supported variable with its default.

| Variable                        | Default     | Description                                                                                                                                                                                                      |
| ------------------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PORT`                          | `9191`      | Port the server listens on (inside the container). Publish the same port (`9191:9191`); if you change it, adjust the mapping and the address in Plex/Jellyfin.                                                   |
| `DATA_DIR`                      | `/app/data` | Directory for `mapping.json`. Must be writable.                                                                                                                                                                  |
| `REQUEST_TIMEOUT_MS`            | `5000`      | Idle timeout per UPnP request (hard deadline: 3×).                                                                                                                                                               |
| `MAX_RESPONSE_BYTES`            | `2097152`   | Maximum accepted UPnP response size (2 MiB).                                                                                                                                                                     |
| `SHUTDOWN_TIMEOUT_MS`           | `30000`     | Hard deadline for graceful shutdown; always at least 3× `REQUEST_TIMEOUT_MS` + 1 s.                                                                                                                              |
| `API_RATE_MAX`                  | `60`        | Maximum API requests per client IP per minute. Only raise this for special setups; the E2E suite uses 1000.                                                                                                     |
| `ALLOW_NON_PRIVATE_IP`          | `false`     | Allow receiver IPs outside RFC1918 (VPN/CGNAT). Loopback and link-local stay blocked.                                                                                                                            |
| `ALLOW_LOOPBACK_RECEIVER`       | `false`     | Allow a receiver on `127.0.0.1` for local mock testing. Keep disabled in production.                                                                                                                             |
| `ADMIN_USER` / `ADMIN_PASSWORD` | –           | Enables HTTP Basic Auth for the UI and `/api/*`. Set both; if only one is set, protected routes fail closed with `503`.                                                                                          |
| `TRUST_PROXY`                   | –           | Number of reverse-proxy hops (or `true`) so rate limiting sees real client IPs.                                                                                                                                  |
| `HSTS`                          | `false`     | Set to `true` behind a TLS-terminating proxy to add `Strict-Transport-Security`.                                                                                                                                 |
| `HDHR_ENABLED`                  | `true`      | Set to `false` to switch off the HDHomeRun emulation below `/hdhr`.                                                                                                                                              |
| `HDHR_FRIENDLY_NAME`            | `-`         | Tuner name in Plex/Jellyfin. `-` (or empty) means automatic: `TechniSat <detected model>`, e.g. `TechniSat DIGIT ISIO STC` (just `TechniSat` until the first successful sync). Set your own name to override it. |
| `HDHR_DEVICE_ID`                | `12345678`  | 8 hex digits. Must be unique per tuner in your network; change it if you run more than one instance.                                                                                                             |
| `HDHR_TUNER_COUNT`              | `2`         | Number of tuners reported to the client (1-16). Informational only, see limitations below.                                                                                                                       |
| `LOG_LEVEL`                     | `info`      | `error`, `warn` or `info`.                                                                                                                                                                                       |
| `LOG_FORMAT`                    | `text`      | `text` or `json` (one JSON object per line, for log collectors).                                                                                                                                                 |
| `TZ`                            | –           | Time zone of the container.                                                                                                                                                                                      |

### HTTP endpoints

| Endpoint                                                                                       | Auth        | Description                                                                                            |
| ---------------------------------------------------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------ |
| `GET /hdhr/discover.json`, `/hdhr/lineup_status.json`, `/hdhr/lineup.json`, `/hdhr/stream/:id` | public      | HDHomeRun emulation, see below.                                                                        |
| `GET /playlist.m3u8`                                                                           | public      | Optional M3U8 playlist. `503` + `Retry-After` while nothing is synced/mapped.                          |
| `GET /health`                                                                                  | public      | Aggregated status JSON (`ok` or `degraded`, last sync, last error).                                    |
| `GET /health/live`                                                                             | public      | Process liveness for container orchestrators. Always `200` while the process is alive.                 |
| `GET /health/liveness`                                                                         | public      | Alias for `/health/live`.                                                                              |
| `GET /health/ready`                                                                            | public      | Readiness. `503` when a configured instance has no usable playlist, otherwise `200`.                   |
| `GET /api/config`                                                                              | Basic Auth¹ | Current settings, version, last sync, last error.                                                      |
| `POST /api/save-settings`                                                                      | Basic Auth¹ | Validates and saves receiver settings without contacting the receiver.                                 |
| `POST /api/fetch-channels`                                                                     | Basic Auth¹ | Syncs with the configured receiver. Changing the receiver address requires `/api/save-settings` first. |
| `POST /api/save-mapping`                                                                       | Basic Auth¹ | Saves the channel-name → ID mapping.                                                                   |
| `GET /api/export-config` / `POST /api/import-config`                                           | Basic Auth¹ | Backup and restore of settings and mapping.                                                            |
| `GET /metrics`                                                                                 | Basic Auth¹ | Prometheus text metrics (`technimapper_*`).                                                            |

The full OpenAPI 3 specification is available at [docs/openapi.yaml](docs/openapi.yaml).

¹ Only enforced if `ADMIN_USER` and `ADMIN_PASSWORD` are set. State-changing `/api/*` requests must use `Content-Type: application/json` and a same-origin `Origin`/`Referer` (when the client sends one); cross-origin attempts are rejected.

## HDHomeRun Emulation (Plex / Jellyfin)

TechniMapper presents itself as an HDHomeRun network tuner. Plex and Jellyfin read the channel list from the API. Which channels appear is decided by your mapping: only channels with an ID are listed, and the ID becomes the channel number.

| Endpoint                       | Purpose                                                                                                                                                                                 |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /hdhr/discover.json`      | Device description (name, tuner count, `BaseURL`, `LineupURL`). The name is `TechniSat <detected model>` unless you set `HDHR_FRIENDLY_NAME`.                                           |
| `GET /hdhr/lineup_status.json` | Tells the client that no scan is running.                                                                                                                                               |
| `GET /hdhr/lineup.json`        | The channel list built from your mapping (`GuideNumber`, `GuideName`, `URL`). The leading number of the receiver's channel name is dropped (`001 Das Erste HD` becomes `Das Erste HD`). |
| `GET /hdhr/stream/:id`         | Answers with an HTTP 302 redirect to the receiver's stream URL, so the MPEG-TS stream flows directly from the receiver to the media center.                                             |
| `POST /hdhr/lineup.post`       | Accepted and ignored (a "scan" has nothing to do, the lineup comes from the mapping).                                                                                                   |

The absolute URLs in the answers are built from the `Host` header of the request, so the emulation works with any port mapping.

**Setup:** add the tuner by address in Plex (_Live TV & DVR_) or Jellyfin (_Live TV → Tuner devices → HDHomeRun_): `http://<server-ip>:9191/hdhr`. Check the address in a browser first: `http://<server-ip>:9191/hdhr/discover.json` must answer with JSON. The copy button in the header of the Web UI copies this address (the default); its menu switches between the tuner address and the M3U8 playlist URL and remembers your choice. After you change the mapping, refresh the channel list in the client.

**Limitations**

- No automatic discovery: Plex looks for HDHomeRun tuners via SSDP (`239.255.255.250:1900`), Jellyfin via the SiliconDust UDP protocol on port `65001` followed by HTTP on port 80. TechniMapper supports neither, so add the tuner by address (`http://<server-ip>:9191/hdhr`).
- No program guide (EPG) is provided. Plex and Jellyfin need a separate guide source to show program data.
- The tuner count is only reported to the client. The number of parallel streams is limited by the receiver itself.
- Streams are redirected, not proxied. The client must be able to reach the receiver's IP address directly, and the receiver must serve the stream to that client.
- If two channels share the same ID, only the first one is listed.
- Compatibility depends on the client version: whether it accepts an address with a path (`/hdhr`) and whether it follows the redirect for live streams is client behavior. This has not been verified against every Plex or Jellyfin version, so test your client first.

## Optional M3U8 Playlist

`http://<server-ip>:9191/playlist.m3u8` serves the same mapped channels as an M3U8 playlist, for example for VLC or other IPTV players. The former address `/playlist.m3u` keeps working. Each entry carries `tvg-id`, `tvg-name` and `tvg-chno` (the channel ID). While nothing is synced or mapped yet, the endpoint answers `503` instead of an empty list, so clients that clean up missing channels never purge them by accident. The copy button in the header of the Web UI copies this address when you choose **M3U8 playlist** in its menu.

## Security

- TechniMapper is built for **trusted home/office networks**. **Do not expose it directly to the internet.**
- Set `ADMIN_USER`/`ADMIN_PASSWORD` and run it behind a TLS-terminating reverse proxy (set `TRUST_PROXY`). Basic Auth over plain HTTP is not encrypted.
- State-changing `/api/*` routes require JSON and a same-origin `Origin`/`Referer`; authentication failures and API requests are rate-limited.
- The receiver address is changed through a separate validated endpoint. A sync never accepts an arbitrary target address, which limits the API's use as a LAN port scanner.
- The web UI is self-contained: fonts and icons are bundled (`public/fonts/`), the browser makes no requests to external hosts.
- `/hdhr/*` and `/playlist.m3u8` are public on purpose (media centers, M3U8 clients, container health checks) and expose your receiver's stream URLs. They are not covered by `ADMIN_USER`/`ADMIN_PASSWORD`.
- Report vulnerabilities as described in [SECURITY.md](SECURITY.md).

### Supply chain

Release images are multi-arch (`linux/amd64`, `linux/arm64`), include an SBOM and provenance attestation, and are signed with [cosign](https://github.com/sigstore/cosign) (keyless). Verify before deploying:

```bash
cosign verify ghcr.io/danielfranze/technimapper-m3u-proxy:latest \
  --certificate-identity-regexp 'https://github.com/danielfranze/technimapper-m3u-proxy/\.github/workflows/release\.yml@.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## Troubleshooting

| Symptom                                                                                                                 | Likely cause / fix                                                                                                                                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Container restarts in a loop (`Restarting (1)`), Portainer shows no IP/ports, log: _Data directory ... is not writable_ | The bind-mounted data directory is owned by `root`. Run `chown -R 1000:1000 <data-dir>` or use a named volume (`technimapper-data:/app/data`).                                                                                        |
| Plex does not find the tuner                                                                                            | Open `http://<server>:9191/hdhr/discover.json` in a browser first; it must answer with JSON. Make sure the published port matches the server port (`9191:9191` with the default `PORT`) and that you enter exactly this port in Plex. |
| Plex/Jellyfin shows no channels                                                                                         | Only channels with an ID are listed. Check `http://<server>:9191/hdhr/lineup.json` in the browser; an empty list `[]` means nothing is mapped yet.                                                                                    |
| The tuner name does not change                                                                                          | The name is `TechniSat <detected model>` until you set `HDHR_FRIENDLY_NAME`. The model is detected on the first successful sync; the client may cache the old name, so remove and re-add the tuner.                                   |
| `/playlist.m3u8` returns `503`                                                                                          | No sync yet, or no channel has an ID. Click **Apply & Fetch**, then map channels and **Save**.                                                                                                                                        |
| _No TechniSat Live-TV containers found_                                                                                 | Wrong IP/port, receiver in standby/off, unsupported model, or no channel list configured on the receiver.                                                                                                                             |
| _Invalid receiver IP_                                                                                                   | Only private IPv4 addresses are allowed. Use `ALLOW_NON_PRIVATE_IP=true` for VPN/CGNAT; loopback additionally needs `ALLOW_LOOPBACK_RECEIVER=true` (local testing only).                                                              |
| _Invalid channel ID for ..._                                                                                            | IDs may only contain letters, digits, `_`, `-`, `.` (max. 32 characters; `.` and `..` are reserved).                                                                                                                                  |
| Status `degraded` in `/health`                                                                                          | Three or more consecutive failed syncs, or no playlist available. See `lastError` in `/health` or the UI tooltip on the sync badge.                                                                                                   |

## Development

Node.js 26 is required (the same version used by CI and the Docker image).

```bash
npm ci
npm run build          # backend -> dist/, frontend -> public/app/js/
npm test               # unit + integration tests (Node's built-in test runner)
npm run coverage       # tests with the built-in coverage report
npm run test:e2e       # end-to-end smoke tests with Playwright
npm run check          # backend type check with tsc --noEmit
npm run check:frontend # frontend TypeScript check
npm start              # http://localhost:9191
```

`npm run build` cleans `dist/` and `public/app/js/` first, so stale output cannot leak into a release.

- `server.ts` – composition root: environment, adapters, startup and graceful shutdown
- `lib/app.ts` – Express app factory (`createApp`, sync orchestration)
- `lib/app-types.ts` – shared `AppDeps`/`RouteContext` types for the app
- `lib/shutdown.ts` – graceful-shutdown orchestration (server, sync, cron)
- `lib/state.ts` – application state, persisted snapshot and repair logic
- `lib/state-store.ts` – immutable `StateStore` class (`get`/`commit`/`update`)
- `lib/config-store.ts` – atomic `mapping.json` persistence
- `lib/receiver.ts` – UPnP/SOAP receiver adapter
- `lib/http/middleware.ts` – auth, CSRF/origin guard, rate limiting, security headers
- `lib/runtime-config.ts` – environment validation
- `lib/logger.ts` – text/JSON logger
- `lib/validation.ts` – facade for input validation (re-exports `lib/domain/*`)
- `lib/domain/ids.ts` – mapping ID rules
- `lib/domain/settings.ts` – settings validation (receiver IP, port, cron, list name)
- `lib/domain/mapping.ts` – mapping utilities (duplicates, partition, sort)
- `lib/error-message.ts` – shared error-to-string helper
- `lib/http-error.ts` – `HttpError` with status factories (`badRequest`, `notFound`, …)
- `lib/m3u8.ts` – playlist generation and sanitizing
- `lib/hdhr.ts` – HDHomeRun emulation (lineup, tuner name, host handling)
- `lib/routes/*.ts` – Express route modules (config, mapping, playlist, health, metrics, hdhr)
- `test/` – unit and HTTP integration tests
- `test-helpers/` – shared test harnesses and dependency builders
- `frontend/` – TypeScript frontend source (`main.ts`, `api.ts`, `lib/{dom,model,view,presenter}.ts`); compiled to `public/app/js/`
- `public/index.html` – Web UI
- `public/app/` – styles plus generated JavaScript under `app/js/` (do not edit by hand)
- `public/fonts/` – bundled fonts (Inter, Material Icons Outlined), see `NOTICE.md`
- `scripts/` – development tools (see below)
- `docs/architecture.md` – runtime overview with Mermaid diagrams, legend and key flows
- `docs/adr/` – architecture decision records, see the [ADR index](docs/adr/README.md)

### Development Tools (`scripts/`)

| Script                                  | Purpose                                                                                                                                               |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `npm run coverage`                      | Backend with V8 coverage, thresholds: lines ≥90 %, branches ≥80 %, functions ≥85 % (generated `dist/`, `public/` and `frontend/` excluded)          |
| `scripts/probe-receiver.js <ip> [port]` | Inspects a receiver's UPnP/ContentDirectory structure and prints the detected model                                                                   |
| `scripts/probe-count.js <ip> …`         | Probes a single object with a custom `RequestedCount` (see [scripts/README.md](scripts/README.md))                                                   |
| `scripts/mock-receiver.js`              | Minimal SOAP mock for manual testing (set `MOCK_RECEIVER_PORT`)                                                                                       |

CI (GitHub Actions) runs type checks, Biome, knip, OpenAPI freshness, unit/integration tests, coverage, `npm audit`, a Trivy image scan and a container smoke test on every push and pull request. Pushing a tag `vX.Y.Z` (matching `package.json`) builds, publishes and signs the release image and creates the GitHub release from the matching `CHANGELOG.md` section (`## [X.Y.Z]`). The tag fails fast if the version or the changelog entry is missing; tags containing a `-` (e.g. `v2.0.0-rc.6`) become pre-releases and do not move the `latest` image tag.

## Third-party fonts

Inter and Material Icons (Outlined) are bundled in `public/fonts/` together with their unmodified license texts (SIL Open Font License 1.1), see [NOTICE](public/fonts/NOTICE.md).

## License

This project is open-source software licensed under the [MIT License](LICENSE). Feel free to use, modify, and distribute it.
