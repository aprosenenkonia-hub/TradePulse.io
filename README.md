# MOEX Analytics Platform — MVP v2.0

Deployable MVP for a MOEX analytics SaaS: Next.js frontend, FastAPI backend, PostgreSQL, Redis, WebSocket, fake AlgoPack collector, Nginx and GitHub Actions.

## Run
```bash
cp .env.example .env
docker compose up --build
```

Open: http://localhost
API: http://localhost:8000/docs

## Pages
- `/` landing
- `/register`
- `/login`
- `/dashboard`
- `/instrument/SBER`

## Notes
Fake collector generates demo candles/quotes. Replace `collector/fake_algopack.py` with a real MOEX AlgoPack client for production.
