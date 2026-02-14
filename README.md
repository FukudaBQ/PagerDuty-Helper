# PagerDuty Helper

Web app to manage PagerDuty: API in Rust, frontend in React.

## Structure

| Directory | Stack   | Description        |
|-----------|---------|--------------------|
| `api/`    | Rust    | Actix-web REST API |
| `web/`    | React   | Vite + React UI    |

## Prerequisites

- **Rust** (API): [rustup](https://rustup.rs)
- **Node.js** 18+ (web): [nodejs.org](https://nodejs.org) or [nvm](https://github.com/nvm-sh/nvm)

## Run locally

**API** (from repo root):

```bash
cd api && cargo run
```

Serves at `http://127.0.0.1:8080`.

**Web** (from repo root):

```bash
cd web && npm install && npm run dev
```

Serves at `http://localhost:5173` and proxies API requests to the backend.

Start both to use the full app.

## License

MIT
