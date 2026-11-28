# Architecture

TechniMapper is a small Node.js/Express service that reads the live channel list
of a TechniSat receiver via UPnP/SOAP, keeps it in memory, and exposes it as an
HDHomeRun tuner and an optional M3U8 playlist.

The runtime is shown in three complementary views:
[1.1 Configuration and synchronization](#11-configuration-and-synchronization),
[1.2 Sync lifecycle](#12-sync-lifecycle), and
[1.3 Delivery and monitoring](#13-delivery-and-monitoring).
The notation used in the diagrams is explained in [1.4 Legend](#14-legend).

## 1. Runtime views

### 1.1 Configuration and synchronization

*Figure 1.1 — Trigger paths, sync pipeline, in-memory state and persistence.*

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 60, "rankSpacing": 80}}}%%
flowchart TB
    subgraph CLIENTS["Clients"]
        UI["Browser UI<br/>vanilla TypeScript"]
    end

    subgraph TM["TechniMapper · Node.js 26 / Express · port 9191"]
        direction TB
        subgraph HTTP["HTTP layer"]
            direction TB
            STATIC["Static assets<br/>public/"]
            MW["Middleware<br/>security headers · Basic Auth<br/>origin guard · API rate limit"]
            API["JSON API<br/>/api/*"]
        end
        subgraph SYNC["Sync pipeline"]
            direction TB
            CRON["Cron scheduler<br/>node-cron"]
            QUEUE["Sync queue<br/>single-flight · bounded backoff"]
            RUNNER["Sync runner<br/>validate · fetch · compare-and-set<br/>rebuild views · persist"]
            RECV["Receiver adapter<br/>UPnP/SOAP · DIDL-Lite"]
        end
        subgraph DATA["State & persistence"]
            direction TB
            STATE[("In-memory state<br/>channels · mapping · lineup<br/>M3U8 cache · sync status")]
            DISK[("mapping.json<br/>DATA_DIR")]
        end
    end

    subgraph RX["TechniSat receiver"]
        SOAP["UPnP ContentDirectory<br/>Browse (SOAP)"]
    end

    UI -->|"loads"| STATIC
    UI -->|"JSON over HTTP"| MW
    MW --> API
    API -->|"fetch-channels<br/>manual sync"| QUEUE
    CRON -->|"due sync"| QUEUE
    QUEUE -->|"one sync at a time"| RUNNER
    RUNNER -->|"Browse"| RECV
    RECV <-->|"SOAP Browse / DIDL-Lite response"| SOAP
    RECV -->|"channels · lists · model"| RUNNER
    RUNNER -->|"apply result<br/>+ rebuildViews()"| STATE
    RUNNER -->|"atomic write"| DISK
    RUNNER -.->|"failure: record error<br/>keep last known good"| STATE
    DISK -->|"load + repair<br/>at startup"| STATE
    API -->|"config · save-settings<br/>save-mapping · import/export"| STATE
    API -.->|"persist()"| DISK
```

### 1.2 Sync lifecycle

*Figure 1.2 — Manual sync from request to response, including stale-result and failure paths. Cron enters the same queue directly, without an API request.*

```mermaid
sequenceDiagram
    autonumber
    actor Trigger as UI / Cron
    participant API as JSON API
    participant Q as Sync queue
    participant R as Sync runner
    participant S as State store
    participant D as mapping.json
    participant RX as TechniSat receiver

    Trigger->>API: POST /api/fetch-channels
    API->>Q: request(performSync)
    Note over Q: single-flight, max 4 waiting
    Q->>R: run when idle
    R->>S: set lastAttemptAt
    R->>RX: Browse (STC or S-series)

    alt receiver fails
        RX--xR: HTTP / SOAP error
        R->>S: record error, keep last-known-good
        R->>Q: backoff 5 s to 300 s
        R-->>API: error
        API-->>Trigger: 502 Bad Gateway
    else response received
        RX-->>R: channels, lists, model
        R->>S: read currentSettings()
        alt target changed during sync
            R-->>API: stale result
            API-->>Trigger: 409 Conflict
        else settings still current
            R->>S: apply channels, lastSync, clear errors
            R->>S: rebuildViews() sets M3U8 + lineup
            R->>D: persistState() atomic
            alt write fails
                D--xR: error
                R->>S: rollback to pre-apply snapshot
                R-->>API: error
            else write succeeds
                R-->>Q: success
                Q-->>API: result
                API-->>Trigger: 200 JSON
            end
        end
    end
```

### 1.3 Delivery and monitoring

*Figure 1.3 — How cached views reach Plex/Jellyfin, M3U8 players and monitoring endpoints.*

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 60, "rankSpacing": 80}}}%%
flowchart LR
    subgraph TM["TechniMapper · Node.js 26 / Express · port 9191"]
        direction LR
        subgraph SOURCE["State & counters"]
            direction TB
            STATE[("In-memory state<br/>channels · mapping · lineup<br/>M3U8 cache · sync status")]
            COUNTERS[("Metrics counters<br/>updated by HTTP middleware<br/>and sync runner")]
            QUEUE["Sync queue<br/>pending requests"]
        end
        subgraph OUT["Endpoints"]
            direction TB
            HDHR["HDHomeRun endpoints (public)<br/>/hdhr/discover.json<br/>/hdhr/lineup.json<br/>/hdhr/stream/:id"]
            PL["Playlist endpoints (public)<br/>/playlist.m3u8 · /playlist.m3u"]
            HEALTH["Health endpoints (public)<br/>/health · /health/live · /health/ready"]
            METRICS["Metrics endpoint (auth)<br/>/metrics"]
        end
    end

    subgraph CLIENTS["Clients"]
        direction TB
        PLEX["Plex / Jellyfin"]
        M3U["M3U8 player"]
    end

    subgraph RX["TechniSat receiver"]
        STREAM["Stream URLs<br/>http(s)://receiver/..."]
    end

    STATE -->|"lineup entries"| HDHR
    STATE -->|"cached M3U8"| PL
    STATE -->|"health data"| HEALTH
    STATE -->|"configured · channels"| METRICS
    COUNTERS -->|"HTTP · sync counters"| METRICS
    QUEUE -.->|"queue length"| METRICS
    PLEX -->|"discover · lineup · stream/:id"| HDHR
    HDHR -->|"302 redirect"| STREAM
    PLEX -.->|"follows redirect"| STREAM
    M3U <-->|"GET playlist / M3U8 with direct receiver URLs"| PL
    M3U -.->|"playback"| STREAM
```

### 1.4 Legend

Arrows are read from their tail to their head:
`STATE -->|"lineup entries"| HDHR` means the in-memory state feeds the
HDHomeRun endpoints. Subgraph colours are decorative; only the boundary and
title carry meaning.

#### Objects

| Element | Meaning |
| --- | --- |
| Rectangle | A component or module inside TechniMapper, e.g. `Sync runner` or `JSON API`. |
| Cylinder `[( ... )]` | Stored data: `In-memory state`, `mapping.json`, or the metrics counters. |
| Box with a title | A boundary or grouping: `Clients`, `TechniMapper`, `TechniSat receiver`, or an inner layer such as `Sync pipeline`. |
| Stick figure (actor) | An external trigger in the sequence diagram: the UI or the cron scheduler. |
| `(public)` / `(auth)` in a label | Endpoint reachable without credentials / protected by Basic Auth when configured. |
| Text on an arrow | The data or operation carried by the connection. |

#### Arrows and frames

| Notation | Meaning |
| --- | --- |
| `-->` | Solid arrow: request, call, or data flow in the arrow's direction. |
| `-.->` | Dotted arrow: secondary or derived path, e.g. a failure path, `queue length`, or a redirect that the client follows. |
| `<-->` | Bidirectional exchange: request and response between the same two objects, e.g. SOAP Browse / DIDL-Lite or playlist request / M3U8 response. |
| `->>` | Synchronous message in the sequence diagram: a call from sender to recipient. |
| `-->>` | Reply or result in the sequence diagram. |
| `--x` | Failed message or error in the sequence diagram. |
| `alt` frame | Alternative branches; the condition is printed in brackets, e.g. `[write fails]` and `[write succeeds]`. |
| Circled number | Message order in the sequence diagram (`autonumber`). |
| `Note` frame | Additional explanation attached to a participant. |

## 2. Key flows

### 2.1 Configuration and synchronization

- **Sync:** `POST /api/fetch-channels` and the cron scheduler both enqueue work
  in the single-flight sync queue. Only one sync runs at a time; additional
  requests wait up to `maxQueue` (4) and failures trigger a bounded backoff
  (5 s to 300 s).
- **Receiver access:** These two paths are the only ones that contact the
  receiver. The adapter supports the STC (`/dev0/srv1/control`) and S-series
  (`/ContentDirectory/Control`) UPnP targets and detects the model from the
  response.
- **Configuration:** `save-settings`, `save-mapping`, and `import-config` update
  the in-memory state and persist `mapping.json` directly. `save-mapping` and
  `import-config` also rebuild the cached playlist and HDHomeRun lineup.
- **Resilience:** A failed sync records the error and keeps the last known good
  channel list, lineup, and playlist. A stale result is discarded if the
  receiver target changed during the sync, and in-memory state is rolled back
  if persistence fails. At startup, `mapping.json` is loaded and repaired.

### 2.2 Delivery and monitoring

- **HDHomeRun:** `/hdhr/discover.json` and `/hdhr/lineup.json` describe the tuner;
  `/hdhr/stream/:id` redirects with HTTP 302 to the receiver stream URL. The
  endpoints are only registered when `HDHR_ENABLED` is not `false`.
- **Playlist:** `/playlist.m3u8` and `/playlist.m3u` serve the cached M3U8 with
  direct receiver URLs. TechniMapper does not proxy media bytes. Without mapped
  channels the endpoints return 503 instead of an empty playlist.
- **Monitoring:** `/health` exposes liveness/readiness from the state. `/metrics`
  combines state values (`configured`, channel count), HTTP and sync counters,
  and the pending sync queue length.
- **Access control:** `/hdhr/*`, the playlist endpoints, and `/health` are
  public. The UI, `/api/*`, and `/metrics` require Basic Auth when `ADMIN_USER`
  and `ADMIN_PASSWORD` are set.

## 3. Related documentation

- [OpenAPI specification](openapi.yaml)
- [Architecture decision records](adr/README.md)
