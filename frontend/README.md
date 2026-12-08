# Frontend - AI Marketing Performance Analyzer

React-based interactive single-page application for uploading marketing datasets, viewing real-time KPIs, and exploring AI-generated recommendations.

## Setup & Run

```bash
npm install
npm run dev
```

The frontend expects the backend at `http://localhost:8000/api/v1` by
default. To use another backend port, create `frontend\.env` with:

```text
VITE_API_BASE_URL=http://localhost:<port>/api/v1
```

## Deploy on Render

The repository root contains a `render.yaml` Blueprint for a Render Static
Site. In Render, choose **New → Blueprint Instance**, select this repository,
and deploy the `market-orbit-frontend` service. It builds this directory with
`npm ci && npm run build`, serves `dist`, and rewrites client-side routes to
`index.html`. The production API URL is set to
`https://market-orbit.onrender.com/api/v1`. The backend and frontend must use
separate Render service URLs: `market-orbit.onrender.com` is the backend, and
the Blueprint's `market-orbit-frontend` service should receive its own URL.

The backend allows `https://market-orbit-frontend.onrender.com` by default.
If Render assigns a different frontend hostname, update
`CORS_ORIGINS` in the backend service's Render environment to a JSON array
containing that exact origin, for example:

```text
["https://market-orbit-frontend.onrender.com"]
```

Save the backend environment change so Render redeploys it. Do not include a
trailing slash or `/api/v1` in the CORS origin. If you set `CORS_ORIGINS`
already, ensure its value includes the frontend origin.
