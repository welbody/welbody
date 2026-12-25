# welbody

Hospital management system.

- `welbody-back/`: the API (FastAPI, PostgreSQL). Deployed on Render with root directory `welbody-back`. Settings are listed in `welbody-back/.env.example`.
- `welbody-front/`: the web app (React, Vite). Deployed on Netlify with base directory `welbody-front`. Needs `VITE_API_URL`.

Start command for the API:

    uvicorn app.main:app --host 0.0.0.0 --port $PORT --proxy-headers --forwarded-allow-ips="*"

Database migrations (run as the database owner, from `welbody-back`):

    alembic upgrade head
