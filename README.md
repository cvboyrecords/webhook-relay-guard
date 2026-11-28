# Webhook Relay Guard

Self-hosted webhook gateway with HMAC-SHA256 signature verification, persistent event logging, exponential backoff retries, and a replay dashboard.

## Overview

Webhook Relay Guard sits between external webhook producers (payment gateways, messaging APIs, CRMs) and internal endpoints to guarantee durability, observability, and controlled recovery when downstream services fail.

## Planned Architecture

- backend/ (Python 3.11+ / FastAPI, SQLAlchemy, HMAC-SHA256, async retry worker, pytest)
- frontend/ (Next.js App Router, TypeScript, Tailwind CSS)
- docker-compose.yml (Local & VPS container orchestration)
- .env.example (Safe configuration template)
- LICENSE (MIT License)

## Roadmap

- [x] Repository initialization & MIT license
- [x] Architecture specification & configuration templates
- [ ] Phase 1: Backend core (FastAPI, SQLAlchemy models, HMAC verification, ingestion API)
- [ ] Phase 2: Asynchronous retry worker & pytest test suite
- [ ] Phase 3: Next.js TypeScript dashboard (event inspector & manual replay)
- [ ] Phase 4: Docker Compose packaging & production deployment guide

## License

Released under the MIT License.
