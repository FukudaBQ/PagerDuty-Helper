# PagerDuty Helper Web

React frontend (Vite). API requests under `/api` are proxied to the Rust backend.

## Setup

```bash
npm install
```

## Run

```bash
npm run dev
```

Open `http://localhost:5173`. Ensure the API is running on `http://127.0.0.1:8080` for backend calls.

## Build

```bash
npm run build
```

Output in `dist/`. Serve with `npm run preview` to test the build.
