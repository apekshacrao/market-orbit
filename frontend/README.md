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
