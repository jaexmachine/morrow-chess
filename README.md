<h1><img src="app/icon.svg" alt="Morrow crown M" width="38" /> Morrow Chess</h1>

[![CI](https://github.com/jaexmachine/morrow-chess/actions/workflows/ci.yml/badge.svg)](https://github.com/jaexmachine/morrow-chess/actions/workflows/ci.yml)
![Version](https://img.shields.io/badge/version-0.1.0-lightgrey)
![License](https://img.shields.io/badge/license-All%20rights%20reserved-lightgrey)

A personal chess mentor for players who want to understand the intent behind their moves and turn recurring mistakes into progress.

## About

Morrow pairs a focused chessboard with deterministic mentor guidance. Players can explore positions, review their decisions, and notice patterns over time without needing an account or a chess engine.

## ✨ Features

- ♟ **Explore positions:** Make legal moves on an interactive board, try alternatives, and undo moves.
- 🧭 **Understand decisions:** Get rule-based mentor notes grounded in the current chess position.
- 🔎 **Review games:** Revisit saved move histories and important moments.
- 📈 **Track progress:** See practice and skill summaries in the workspace.
- 💾 **Save locally:** Practice sessions are saved in the current browser; local server storage is also available for development.
- ◉ **Follow the idea:** The landing page introduces Morrow with a scroll-responsive ASCII pawn and a movable board demo.

## 🚀 Quick start

### Requirements

- Node.js 24.x
- npm

### Run locally

```bash
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). No database or account is required for browser-local practice saves.

## 🗺️ App routes

| Route | What it’s for |
|---|---|
| `/` | Landing page and interactive board demo |
| `/app` | Learner dashboard |
| `/play` | Play and explore chess positions |
| `/review` | Review saved games and key moments |
| `/progress` | View practice and skill progress |

## 💾 Saving games and configuration

Practice sessions are saved to browser `localStorage`, so they stay in that browser profile and device. The games API also stores data in `.data/chess.sqlite` during local development. This SQLite file is local development storage; it is not durable storage for Vercel.

| Variable | Required | Purpose |
|---|---|---|
| `DATABASE_URL` | No | Optional Postgres connection string for shared server-side game storage. |

To configure Postgres locally, copy `.env.example` to `.env.local` and set `DATABASE_URL`. In Vercel, add the variable through the project’s environment settings. Without it, browser-local saves still work; server API storage is unavailable on deployments without a database. See the [Vercel deployment guide](docs/VERCEL_DEPLOYMENT.md) before enabling shared storage.

**Prototype limitation:** Morrow has no accounts or per-player data isolation. If you configure a shared database, the game API can expose shared saved games to all visitors. Use deployment protection for private demos until account and access controls are implemented.

## 🔌 API

| Method and route | Purpose |
|---|---|
| `GET /api/chess/summary` | Return learner summary, recent games, and skill snapshots. |
| `POST /api/chess/mentor` | Validate a candidate move and return a deterministic coaching note. |
| `GET /api/chess/games` | List saved practice sessions. |
| `POST /api/chess/games` | Validate matching PGN/FEN data and save a practice session. |

The games API validates the submitted move history and board position. API details and data flow are documented in [Architecture](docs/ARCHITECTURE.md).

## Development and CI

```bash
npm run typecheck
npm audit --audit-level=high
npm run build
npm start
```

GitHub Actions runs type checking and the dependency audit on pushes to `main`, version tags, and pull requests. It runs a production build after both checks pass. There is not yet an automated unit, integration, or browser-test suite; these commands should not be treated as behavioral tests. See [Testing and reliability](docs/TESTING_AND_RELIABILITY.md).

## ☁️ Deploy to Vercel

Import this repository into Vercel and use the detected Next.js settings. The app can be deployed without a database for browser-local saves. Configure Postgres only when shared server-side game storage is needed, and protect the deployment while there are no accounts. Follow the [deployment guide](docs/VERCEL_DEPLOYMENT.md) for setup and limitations.

## Security and privacy

The prototype does not have user accounts and stores browser saves in the current browser profile. Avoid submitting sensitive personal information. Read [Security and privacy](docs/SECURITY_AND_PRIVACY.md) and [SECURITY.md](SECURITY.md) before exposing a deployment or reporting a vulnerability.

## Contributing

This is a private prototype. Coordinate changes with the repository owner before opening a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md) for local checks and change expectations.

## Documentation

The [`docs/`](docs/README.md) index links to the project overview, architecture, deployment, reliability, security, and roadmap documents.

## License

Copyright © 2026 Jae Hyun Tukushima. All rights reserved. See [`LICENSE`](LICENSE). No reuse or redistribution rights are granted.

## Project status

Active private prototype. Mentor guidance is deterministic and rule-based; the app does not include a chess engine or claim engine analysis. See the [roadmap](docs/ROADMAP.md) for planned work.
