# Signal Atlas - cold-chain telemetry dashboard (demo)

**Live demo:** https://ziadtaham.github.io/signal-atlas/

A dark, dense operations dashboard for a cold-chain pharma fleet. One fleet, one excursion, one financial consequence: the page shows a temperature breach, converts it into a contractual penalty per minute, and keeps a ring buffer of the frames that led to it.

It is a front-end demo. There is no sensor feed and no backend. Every number on the page comes from a fixed sample set held in the page's own script, and the page says so at the top.

## What the page does

- **Fleet summary row** - fleet id, core temperature against target, penalty rate, cumulative liability.
- **SLA liability panel** - excursion duration, insured cargo value and the penalty due, with a button that recomputes the liability in the browser from the sample inputs.
- **Flight recorder panel** - a simulated 500-frame ring buffer; "Capture Ring Snapshot" writes twelve sample frames into the console, and "Throttle LOD" changes a state label.
- **Demo checks** - evaluates four checks against the sample state on the page (penalty equals rate times excursion, excursion over threshold, cargo value in cents, buffer capacity set) and prints the results.
- **Console panel** - where every control writes its output.

Nothing is fetched from a server. An earlier version of this page called `/api/telemetry/...` endpoints on a Cloudflare worker; on a static host those calls fail, so the controls now compute locally. `client/_worker.js` is that worker, kept in the repo for reference and not used by the live demo.

## Sample data, plainly

- Fleet `COLD-CHAIN-04` is invented.
- The temperature, cargo value, contract rate and excursion length are fixed sample values, not readings.
- `$185 / min` and `$125,000` cargo value are sample inputs; the liability figure is their product, computed on the page.
- The ring buffer is simulated frame by frame in the browser.
- The design target of 60 fps is a target, not a measured rate. This page has no 3D layer to measure.

## Stack

Static HTML, Tailwind via CDN, and vanilla JavaScript. No build step for the live demo: the deployed page is `client/index.html` copied to the `gh-pages` branch.

The repo also contains a React 19 + Vite + TypeScript app shell (`client/src`, `server/`), a set of domain tests, and a Cloudflare worker. Those are from earlier directions of this project - a WebGL telemetry engine with a five-gate test harness, and before that a written field guide to AI-assisted engineering - and none of them are what the live demo runs.

## Earlier directions still in the repo

| Path | What it is | Used by the live demo |
|---|---|---|
| `client/index.html` | The dashboard that is deployed | Yes |
| `client/_worker.js` | Cloudflare worker with the `/api/telemetry/*` endpoints | No |
| `client/src`, `server/` | React/Vite app shell from the field-guide direction | No |
| `scripts/`, `test/` | Five-gate test harness (SQLite, idempotency, DOM scan, Playwright reload) | No |
| `UBIQUITOUS_LANGUAGE.md`, `docs/` | Domain notes from the WebGL engine direction | No |

## Run it locally

```bash
npx serve client      # serve the dashboard as-is
```

Or open `client/index.html` directly in a browser.

## Honest notes

This is a design and front-end build of an operations dashboard, not a working telemetry product. It has no authentication, no persistence and no live data. The numbers are sample values and the console output is generated in the browser so the controls do something visible instead of failing.
