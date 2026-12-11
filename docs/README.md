# Morrow Chess documentation

## Start here

The [project README](../README.md) has the quick start, routes, save behavior, API overview, and deployment summary. Use this index for deeper maintainer documentation.

To run locally, install Node.js 24.x, run `npm ci`, then `npm run dev`. Browser-local game saves work without a database. See the [Vercel deployment guide](VERCEL_DEPLOYMENT.md) before configuring shared Postgres storage.

## Maintainer reference

| Document | Purpose |
|---|---|
| [Project overview](PROJECT_OVERVIEW.md) | Product scope, audience, features, and status |
| [Architecture](ARCHITECTURE.md) | Routes, components, and data flow |
| [Vercel deployment](VERCEL_DEPLOYMENT.md) | Vercel setup, database configuration, and prototype access limits |
| [AI interaction guide](AI_INTERACTION_GUIDE.md) | Project-specific agent and change guidance |
| [Refactoring plan](REFACTORING_PLAN.md) | Current organization and planned structural work |
| [Testing and reliability](TESTING_AND_RELIABILITY.md) | Local checks and CI behavior |
| [Improvement areas](IMPROVEMENT_AREAS.md) | Known limitations and technical debt |
| [Security and privacy](SECURITY_AND_PRIVACY.md) | Data handling, trust boundaries, and risks |
| [Roadmap](ROADMAP.md) | Short-, medium-, and long-term priorities |
