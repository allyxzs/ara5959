# Beekeeping & Pollinators Curator · ARA 5959

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5959/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5959/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Beekeeping & Pollinators Curator logo">

**Organizer for beekeeping equipment.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Organizer for beekeeping equipment. The demo is offline and deterministic: same input, same output, every time.

- Rank by the property you actually have: your soil, water, seasons and notes on this device beat any generic list, and farm data stays private.
- Bees work the whole property: flowers through the year, calm handling, clean equipment and records of each harvest keep the apiary healthy.
- Progress is information, not pressure: a slower field week is data for the plan, and the season sets the pace before any deadline. For animal, pest, health or emergency decisions, seek a qualified professional or emergency services.
- Everything stays on this device: export a local JSON backup you control; nothing about your property, animals, customers or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:59590> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Entries to rank (hive tasks)** = `52.0`
- **Already ranked** = `13.0`
- **Ranked per week** = `2.0`
- **Weeks of curation** = `7.0`

Outputs:

- **Still to rank**: `39.0`
- **Needed per week**: `5.57`
- **Projected ranked**: `27.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5959 demo
Beekeeping & Pollinators Curator
{"agent": "ara5959", "name": "Beekeeping & Pollinators Curator", "inputs": [52.0, 13.0, 2.0, 7.0], "result": [39.0, 5.57, 27.0, 25.0]}
$ ./bin/ara5959 calculate 52.0 13.0 2.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5959","port":59590}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your property, crops, animals and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It does not replace a qualified agronomist, veterinarian or emergency services, gives no personalized agronomic or veterinary recommendation and promises no yield or price. Animal handling, pests, health and emergencies are educational only. Bees work the whole property: flowers through the year, calm handling, clean equipment and records of each harvest keep the apiary healthy.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (59xx · Field, Agriculture & Rural Life).
