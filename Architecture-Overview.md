# Architecture Overview

## Stack
- **Frontend**: React 18 + TypeScript + Tailwind CSS (Vite)
- **Backend**: Node.js + Express
- **Data**: JSON seed files (zero database setup)
- **Charts**: Recharts
- **CI**: GitHub Actions
- **Containers**: Docker + Docker Compose

## Layers

┌─────────────────────────────────┐
│  React Frontend  :5173          │
│  9 pages · Recharts · Router    │
└──────────────┬──────────────────┘
│ /api proxy
┌──────────────▼──────────────────┐
│  Express API  :3001             │
│  scoringEngine · migrationEngine│
└──────────────┬──────────────────┘
│ fs.readFile
┌──────────────▼──────────────────┐
│  JSON Seed Data                 │
│  systems · initiatives · etc.   │
└─────────────────────────────────┘
## Key Services
- **scoringEngine.js** — health score and risk score calculation
- **migrationEngine.js** — initiative priority and wave assignment
- **dataService.js** — JSON file loader with in-memory cache

## Architecture Decision Records
See `docs/adr/` in the repository:
- ADR-001: Stack selection
- ADR-002: Scoring model design
- ADR-003: JSON seed data approach