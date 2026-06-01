# Getting Started

## Prerequisites
- Node.js 18+
- npm 9+
- Docker Desktop (optional, for containerised run)

## Local Run (No Docker)

```bash
git clone https://github.com/YOUR-USERNAME/steelworks-aef.git
cd steelworks-aef
npm install
cp backend/.env.example backend/.env
npm run dev
```

Open http://localhost:5173

## Docker Run

```bash
docker compose up --build
```

Open http://localhost:80

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start both frontend and backend |
| `npm test` | Run backend test suite |
| `npm run validate-data` | Check seed data integrity |
| `npm run build` | Build frontend for production |