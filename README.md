# Failover Radar

[![tests](https://github.com/david7ohara/failover-radar-v2/actions/workflows/test.yml/badge.svg)](https://github.com/david7ohara/failover-radar-v2/actions)

**An operator-oriented disaster-readiness prototype.** Failover Radar shows live earthquake data and cloud and SaaS status side by side on an interactive 3D globe, measures how close each quake is to a set of cloud regions, and turns what it sees into a checklist and two copy-ready briefs.

| | |
|---|---|
| Live app | https://failover-radar-v2-production.up.railway.app (no login, no keys) |
| Demo video | **Pending — add the YouTube link when published.** |
| Repository | https://github.com/david7ohara/failover-radar-v2 |
| Engineering log | [KIRO_LOG.md](KIRO_LOG.md) |
| Built for | Kiroween 2026, Frankenstein category |

## What this is, and what it is not

- It **is** a read-only assessment tool: you open it, pick your stack, and it shows what is nearby and what is degraded.
- The Tokyo M6.8 earthquake is a **controlled simulation**, always labeled SIMULATION. It is a demo input, not real data.
- It does **not** reroute traffic, switch DNS, migrate workloads, send alerts or perform any failover. The "nearest alternative" is a distance calculation, labeled "health not verified".
- It is a prototype. It is not production-ready and has not been load tested.

## Problem

When a large earthquake happens near a region that hosts your workloads, an on-call engineer has to cross-reference seismic coordinates, cloud region locations and provider status pages by hand, under time pressure, across separate sites. Most of that lookup is mechanical, and it is easy to get wrong or to word badly in an incident channel.

## Solution

Failover Radar automates the mechanical part and stays honest about what it cannot know:

1. It fetches live USGS earthquakes and GitHub and Cloudflare status.
2. It computes great-circle distances to six cloud regions and flags any region within 300 km as NEARBY.
3. It names the nearest other region by distance, labeled "health not verified".
4. It lets the user choose their own regions and providers (My Stack), stored only in the browser.
5. It generates a template checklist, an incident brief and a stack runbook as plain text, built from fetched data and documented rules.

## Features

**Data**
- Live USGS M4.5+ earthquakes from the past 24 hours
- GitHub Status and Cloudflare Status (Atlassian Statuspage format)
- Asynchronous fetching, in-memory TTL caching, and a stale-data fallback that labels old data with its last successful fetch time

**Analysis**
- Haversine great-circle distance (R = 6371.0 km) from each earthquake to six approximate AWS regions
- Classification: `NEARBY (within 300 km)` when distance <= 300.0 km, otherwise `CLEAR`
- Nearest alternative region by distance, labeled "Nearest alternative by distance (health not verified)"

**Interface**
- Rotating Three.js 3D globe with region markers, earthquake markers, animated route arcs and camera focus on the nearby hub in simulation. Routes and moving packets are illustrative, not live traffic
- Provider status panels and an earthquake summary with source links
- My Stack drawer, saved in the browser only and never sent to the server
- Operator checklist (template-based), Copy incident brief, Copy stack runbook (plain text for Slack, Discord, email or tickets)
- Persistent SIMULATION banner whenever simulated data is shown

**Integrity**
- No generative AI at runtime. Every number shown is fetched or computed by a documented rule
- Cautious wording: seismic proximity and provider status are presented as separate signals, and no causal claim is made
- HTTPS-only source links in generated text

## Built with Kiro

- Specs: `.kiro/specs/01-failover-radar/` (requirements, design, tasks)
- Steering: `.kiro/steering/` (product, tech, data-integrity rules)
- Hook: `.kiro/hooks/run-tests.json` (configured to run the backend tests after Kiro edits backend files)
- Prompts: `kiro-prompts/`, one task per session with an approval gate
- Task-by-task record, including what was done by hand: [KIRO_LOG.md](KIRO_LOG.md)

## Incident-processing workflow

```mermaid
flowchart LR
    A["USGS GeoJSON"] --> D["FastAPI /api/radar"]
    B["GitHub Status"] --> D
    C["Cloudflare Status"] --> D
    D --> E["TTL cache with stale fallback"]
    D --> F["Haversine distance to 6 regions"]
    F --> G{"Within 300 km?"}
    G -- yes --> H["NEARBY and nearest alternative"]
    G -- no --> I["CLEAR"]
    H --> J["Globe and panels"]
    I --> J
    J --> K["Template checklist"]
    J --> L["Copy incident brief"]
    J --> M["Copy stack runbook"]
```

## Architecture

```mermaid
flowchart TB
    subgraph Browser
        UI["Three.js globe and panels"]
        MS["My Stack (localStorage only)"]
        GEN["Checklist, brief and runbook builders"]
    end
    subgraph Server["FastAPI container (Railway)"]
        API["/api/health, /api/radar, /api/checklist"]
        FEED["Async feed fetchers"]
        CACHE["In-memory TTL cache"]
        PROX["Proximity and nearest-alternative rules"]
    end
    UP["USGS, GitHub Status, Cloudflare Status"]
    UI --> API
    MS --> GEN
    API --> FEED --> UP
    FEED --> CACHE
    API --> PROX
```

The backend is stateless apart from its in-memory cache. The frontend is vanilla JavaScript with no build step.

## Technology stack

| Layer | Choice |
|---|---|
| Backend | Python 3.11, FastAPI, httpx, Pydantic, uvicorn |
| Frontend | HTML, CSS, vanilla JavaScript, Three.js r128 (loaded from cdnjs) |
| Tests | pytest, Hypothesis (property-based), `node --test` |
| CI | GitHub Actions (`.github/workflows/test.yml`) |
| Packaging and hosting | Dockerfile listening on `$PORT`, deployed on Railway |
| Development tooling | Kiro CLI 3.5.0 (specs, steering, hooks), GitHub Codespaces |

## External data sources

| Source | Endpoint | Cache |
|---|---|---|
| USGS Earthquake Hazards Program | `https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/4.5_day.geojson` | 60 s |
| GitHub Status | `https://www.githubstatus.com/api/v2/summary.json` | 300 s |
| Cloudflare Status | `https://www.cloudflarestatus.com/api/v2/summary.json` | 300 s |

Globe imagery uses the Earth texture hosted at `https://threejs.org/examples/textures/planets/earth_atmos_2048.jpg`. Three.js is MIT licensed. The texture is a separate asset; its license and attribution should be checked independently.

## Controlled disaster simulation

`GET /api/radar?simulate=true` adds exactly one synthetic event: **SIMULATION-1, M6.8, offshore Tokyo**. Everything derived from it is computed by the same rules as live data: in the live demo the distance to `ap-northeast-1` (Tokyo) was 113.2 km, so Tokyo is classified NEARBY and `ap-southeast-1` (Singapore) is named as the nearest alternative.

The event is titled "SIMULATION", carries `simulated: true`, and is excluded from live counts. It is a controlled demonstration input, not a real earthquake and not a live infrastructure event.

## API

| Endpoint | Behavior |
|---|---|
| `GET /api/health` | Returns a short OK response. |
| `GET /api/radar?simulate=false` | Returns quakes, provider status, per-region proximity and classification, nearest alternatives, `generated_at_utc` and attribution. With `simulate=true` it also includes the simulated event. |
| `GET /api/checklist` | Builds the template checklist on the server from its own data. Invalid identifiers return 404. |

**Failure behavior:** if an upstream feed fails or times out, the API still responds. It returns the last good data for that feed with `stale: true` and `last_success`, or an empty list if none exists. One failing provider does not block the others.

## Installation

Requirements: Python 3.11+, and Node.js only if you want to run the frontend tests.

```bash
git clone https://github.com/david7ohara/failover-radar-v2.git
cd failover-radar-v2
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/uvicorn backend.main:app --port 8000
```

Open http://localhost:8000. No API keys are needed.

Docker (the Dockerfile reads `PORT`; this exact command has not been run locally, Railway builds from the same Dockerfile):

```bash
docker build -t failover-radar .
docker run -p 8000:8000 -e PORT=8000 failover-radar
```

## Repository structure

```text
backend/            FastAPI app, feed fetchers, proximity rules, checklist, tests
frontend/           index.html, app.js, brief.js, runbook.js, stack.js, globe code, tests
.kiro/specs/01-failover-radar/
                    requirements.md, design.md, tasks.md
.kiro/steering/     product.md, tech.md, data-integrity.md
.kiro/hooks/        run-tests.json
kiro-prompts/       prompts used to steer Kiro, task by task
.github/workflows/  test.yml (CI)
Dockerfile          container for Railway
KIRO_LOG.md         engineering log
```

## Testing

```bash
.venv/bin/python -m pytest -q
node --test frontend/*.test.js
```

Verified results at the last manual run:

| Test suite | Result |
|---|---:|
| Python / pytest | 70 passed |
| JavaScript / Node test runner | 55 passed |
| **Total** | **125 passed** |

Property-based tests (Hypothesis) cover the distance and severity logic. Tests use saved sample data and make no network calls.

The GitHub Actions workflow runs the Python and JavaScript test suites on pushes to `main` and pull requests. The developer reports 11 successful workflow runs.

## Current limitations

- Simulated scenario only. No automatic rerouting, DNS switching, migration or any infrastructure change.
- "Nearest alternative" is distance only. Region health is never verified.
- Six AWS regions with approximate, city-level coordinates.
- Only GitHub and Cloudflare status are monitored.
- Public status pages can lag real incidents, so a clear dashboard is not proof that nothing is wrong.
- In-memory cache: it resets when the server restarts, and one instance is assumed.
- No alerts, accounts or notifications. A user has to open the page.
- The 3D globe requires WebGL.

## Roadmap

Not built, listed for direction only:
- Alerts (Slack, Discord, email) for the providers and regions a user selects
- More status sources, including cloud-provider health feeds
- Verified region-health inputs before any alternative is suggested
- Optional integrations for real failover actions, behind explicit human approval
- Team sharing and saved stacks

## Data sources, credits and license

Seismic data: USGS Earthquake Hazards Program. Status data: GitHub Status and Cloudflare Status. Globe rendering: Three.js. Earth texture: hosted by the Three.js examples site at `https://threejs.org/examples/textures/planets/earth_atmos_2048.jpg`; verify the separate texture license and attribution before redistribution.

Released under the MIT License (see `LICENSE`).