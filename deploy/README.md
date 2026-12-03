# Container image

`deploy/Dockerfile` builds OpenMCT, with the Nucleares telemetry plugin, as a static production build served by unprivileged nginx (uid 101) on port **8080**.

## What the image serves

| Path | Purpose |
| --- | --- |
| `/` | The OpenMCT dashboard (`index.html`, scripts, styles, `data/dashboards.json`) |
| `/mct_nuke/` | Reverse proxy to the Nucleares collector: its HTTP API and the `/realtime` websocket. The `/mct_nuke` prefix is removed before the request is passed on. |
| `/healthz` | Returns `ok`; used by the image's `HEALTHCHECK` |

The dashboard and the collector share one origin, so the browser needs no CORS: the proxy removes the collector's `Access-Control-*` headers, and refuses (`403`) a websocket upgrade whose `Origin` names a different host than the request was sent to. Pages on other sites therefore cannot read the telemetry. nginx resolves the collector's name per request: the dashboard is served even while the collector is down, and `/mct_nuke/` answers `502` until it is reachable. Websocket connections stay open for up to a day without traffic, so a paused game does not drop the realtime feed.

## Configuration

| Variable | Default | Meaning |
| --- | --- | --- |
| `MCT_NUKE_UPSTREAM` | `mct_nuke:8081` | `host:port` of the collector, as reachable from this container |

The default matches the `mct_nuke` service in the Compose setup.

## Tags

Images are published to `ghcr.io/nomad-geek/openmct` for `linux/amd64`:

- `latest`: the newest build of `master`
- `X.Y.Z`: a `nucleares-vX.Y.Z` tag
- `sha-<short sha>`: every build

## Building locally

```sh
docker build -f deploy/Dockerfile -t openmct-nucleares .
docker run --rm -p 8080:8080 -e MCT_NUKE_UPSTREAM=collector-host:8081 openmct-nucleares
```

Set `MCT_NUKE_UPSTREAM` to a name or address the container can resolve and reach.

The build stage needs about 4.5 GB of memory (the webpack heap is capped at 3 GiB).

## Running with the collector

The Compose file that runs this image together with the collector, and its settings, are in the [`nomad-geek/mct_nuke`](https://github.com/nomad-geek/mct_nuke) README.
