# Your Next Binge

A React Native for Vega (Fire TV) app for discovering movies available to
stream, rent, or buy in India. Live TMDB metadata, provider filters, persistent
watchlists, and an optional semantic-search service help narrow the choice.

**This is a discovery app, not a video player.** It shows provider availability;
it does not host or play movies. Availability can change and should be checked
with the provider.

## Features and boundaries

- Popular India-available movies and a row filtered to selected services.
- Movie details with Stream, Rent, and Buy provider groups.
- A device-persisted watchlist and service preferences.
- Semantic search using a host-side query encoder and bundled document vectors,
  with TMDB keyword search and local title-matching fallbacks.
- A mood-based browsing flow and bundled catalog for use without a TMDB key.

The demo UI fixes the region to `IN`. Trailer playback is not included.
Physical Fire TV hardware compatibility is not established here.

## How discovery works

```text
TMDB discover + India watch-provider filters → Home → Details → My List
Query → optional embedding server → on-device cosine search over bundled vectors
      → fallback: TMDB keyword search → local title matching
```

The popular-movies row uses TMDB's discover endpoint with `watch_region=IN`,
not the trending endpoint, which does not apply that filter. Provider offers
include `flatrate`, `free`, `ads`, `rent`, and `buy`; the UI groups the first
three under Stream.

## Prerequisites

- Amazon's Vega SDK and its required development environment.
- A Vega Virtual Device (VVD) or compatible target configured through the SDK.
- Node.js and npm compatible with the Vega SDK's React Native tooling.
- A TMDB API credential for live metadata and availability.
- Optional: `uv` and Python 3.12 on the host for the embedding service.

This uses the Vega React Native toolchain, not a standard Android React Native
build. Follow the SDK's device setup instructions before installing the app.

## Local configuration

```bash
cd app
npm install
npm run setup:config
$EDITOR src/config.local.ts
```

The setup script copies `src/config.example.ts` only when the local file does
not already exist. Configure either `TMDB_API_KEY` or `TMDB_ACCESS_TOKEN`.
`EMBED_BASE_URL` selects the optional embedding service.

`config.local.ts` is gitignored. Credentials in this client configuration are
bundled with the app, so do not treat them as server-side secrets or distribute
production credentials in a demo build. Never commit credential values. Check
invalid credentials in the TMDB dashboard before rebuilding.

## Optional semantic-search service

From the repository root:

```bash
uv python install 3.12
uv venv --python 3.12 tools/server/.venv
uv pip install --python tools/server/.venv/bin/python -r tools/server/requirements.txt
tools/server/.venv/bin/python tools/server/embed_server.py
curl -s localhost:8000/health
```

The FastAPI service uses `sentence-transformers/all-MiniLM-L6-v2`, downloading
the model on first start. The VVD reaches the host at `http://10.0.2.2:8000`;
the development manifest allows cleartext traffic to that host.

The server defaults to `0.0.0.0:8000` so the VVD can reach it. This exposes the
port on host network interfaces: use a trusted development network and firewall,
and do not expose this unauthenticated service publicly.

If the service is unavailable, search falls back to TMDB keyword search and
then local title matching. See [server setup and configuration](tools/server/README.md).

### Refreshing the bundled index

Export either `TMDB_ACCESS_TOKEN` or `TMDB_API_KEY` securely in your local
environment, then run from the repository root:

```bash
tools/server/.venv/bin/python tools/embed/build_index.py
```

The builder writes `app/src/data/embedding-index.json` and caches raw responses
in a gitignored `.cache/` directory. The document and query encoders must use
matching models. See [index-building details](tools/embed/README.md).

## Build, install, and checks

From `app/`:

```bash
npx tsc --noEmit
npm run lint
npm test
npm run build:debug
npm run build:release
```

With the Vega SDK on `PATH` and a device or VVD connected:

```bash
vega device install-app --directory . --buildType Debug
vega device launch-app --directory .
```

For connection or installation errors, check the SDK version, target device,
local credentials, and host networking before rebuilding.

## Source map

| Concern | Location |
| --- | --- |
| App shell and state hydration | [app/src/App.tsx](app/src/App.tsx) |
| Route stack | [app/src/navigation/routes.ts](app/src/navigation/routes.ts) |
| TMDB client and response mapping | [app/src/services/tmdb.ts](app/src/services/tmdb.ts) |
| Cache and persistence | [app/src/services](app/src/services/) |
| Screens and focus-aware UI | [screens](app/src/screens/), [components](app/src/components/) |
| Search encoder | [tools/server](tools/server/) |
| Bundled-index builder | [tools/embed](tools/embed/) |

## Data and attribution

- Movie metadata and artwork come from [TMDB](https://www.themoviedb.org/).
  **This product uses the TMDB API but is not endorsed or certified by TMDB.**
- Watch-provider availability is supplied through TMDB using
  [JustWatch](https://www.justwatch.com/) data; credit JustWatch when displaying
  that availability.
- The bundled index contains identifiers, titles, years, provider names, and
  numeric vectors, not synopses or artwork.
- Overviews are fetched live and cached on device for at most 24 hours.
  Posters and backdrops are loaded from `image.tmdb.org` at runtime.
