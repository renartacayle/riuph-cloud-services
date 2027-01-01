# riuph-cloud-services

[![Release](https://img.shields.io/badge/release-v1.0.0-38BDF8?style=flat-square)](https://github.com/renartacayle/riuph-cloud-services/releases/tag/v1.0.0)
[![Live Gateway](https://img.shields.io/badge/live-ats.riuph.me-10B981?style=flat-square)](https://ats.riuph.me)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

Unified multi-domain **Express 5 + React 19** gateway serving two web applications from a single Node.js / Docker service via host-based routing:

1. **ATS Master HRD Screener** (`ats.riuph.me`) — Resume parsing (`pdf-parse`, `mammoth`) and structured ATS screening.
2. **Academic Plagiarism & AI Integrity Engine** (`checker.riuph.me`) — Academic similarity and AI integrity checking.

## Health Check
- `GET /health` returns JSON status, process uptime, timestamp, and service states (`ats`, `checker`).

## Quick Start

```bash
npm install
npm run build        # Builds apps/ats and apps/checker via Vite
npm run start        # Starts master gateway (server.js)
```

Individual builds:
```bash
npm run build:ats
npm run build:checker
```

## Docker
A `Dockerfile` and `Procfile` are included for single-container deployment (Render, Heroku, or self-hosted Docker).

## License

MIT — see [LICENSE](LICENSE).
