# Urban Life Planner · ARA 6096

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6096/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6096/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Urban Life Planner logo">

**Planner for the week in the city.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Planner for the week in the city. The demo is offline and deterministic: same input, same output, every time.

- Anchor the week with one fixed pleasure: market Saturday, library Tuesday, the park bench that is yours on Sunday.
- Cluster errands by neighborhood, not by urgency: one trip across town should solve three things, not one.
- Leave one evening deliberately empty: the city rewards slack with invitations you cannot schedule.
- Everything stays on this device: export a local JSON backup you control; your week never leaves this machine.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:60960> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **City plans to schedule this month** = `35.0`
- **Already scheduled** = `12.0`
- **Scheduled per week** = `5.0`
- **Weeks in the plan** = `4.0`

Outputs:

- **Still to schedule**: `23.0`
- **Needed per week**: `5.75`
- **Projected scheduled**: `32.0`
- **Progress so far (%)**: `34.29`

```console
$ ./bin/ara6096 demo
Urban Life Planner
{"agent":"ara6096","name":"Urban Life Planner","inputs":[35.0,12.0,5.0,4.0],"result":[23.0,5.75,32.0,34.29]}
$ ./bin/ara6096 calculate 35.0 12.0 5.0 4.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6096","port":60960}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your neighbors, home and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device; no data about neighbors or your home is sent anywhere. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. Health and emergencies are educational only: in an emergency, call the emergency services. Cluster errands by neighborhood, not by urgency: one trip across town should solve three things, not one.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (60xx · Neighborhood, City & Urban Life).
