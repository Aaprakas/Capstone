# NetPulse Dashboard

The React and TypeScript dashboard for the NetPulse device-monitoring API. Browse devices, update their status, and review alerts from one interface.

## Run locally

Start the backend first using the [project quick start](../README.md#get-started). Then, from this directory:

```bash
npm ci
npm run dev
```

Open [localhost:5173](http://localhost:5173). The dashboard connects to `http://localhost:8000` by default. To use another API URL, copy `.env.example` to `.env` and set `VITE_API_BASE_URL`. The backend's CORS configuration must also allow the dashboard's origin.

Vite requires Node.js 20.19+ (20.x) or 22.12+.

## Checks

```bash
npm run build
npm run lint
```

API requests live in [`src/api/`](src/api/); pages, reusable components, and data hooks are in their corresponding directories under `src/`.
