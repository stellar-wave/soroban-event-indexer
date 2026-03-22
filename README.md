# Soroban Event Indexer

A production-ready, pluggable event indexing service for Soroban smart contracts. Subscribe to any contract's events, parse XDR payloads, and expose them via a clean REST API — no custom infrastructure required.

## Features

- Poll any Soroban contract for events by contract ID and event topic
- Pluggable parser registry — add a parser per contract type (DEX, NFT, Vault, etc.)
- REST API with filtering by contract, event type, and ledger range
- Server-Sent Events (SSE) endpoint for real-time event streaming
- PostgreSQL + SQLite backends with Docker Compose for one-command setup

## Technical Architecture

- **Indexer Service:** Node.js + TypeScript + `stellar-sdk`. Uses `getEvents` RPC method to poll for contract events per ledger range. Each event is routed through a parser registry that decodes XDR `ScVal` fields into typed JSON objects before writing to the database.
- **Storage Layer:** PostgreSQL schema managed via SQL migration files. A lightweight SQLite adapter is provided for local development and testing without running a full Postgres instance.
- **REST API:** Express.js server exposing `GET /events`, `GET /events/:contractId`, `GET /events/:contractId/:topic`, and `GET /events/stream` (SSE). Supports cursor-based pagination for high-volume contracts.

## Project Structure
soroban-event-indexer/
├── indexer/
│   └── src/
│       ├── index.ts
│       ├── parsers/
│       ├── handlers/
│       └── db/schema.sql
├── api/
│   └── src/
│       ├── index.ts
│       ├── routes/
│       └── middleware/
├── config/default.yaml
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── tests/
│   ├── unit/
│   └── integration/
└── docs/api-reference.md
## Getting Started

### Prerequisites
- Node.js >= 18
- Docker + Docker Compose (for Postgres)

### Install & Run

bash
# Start with Docker
cd docker && docker-compose up

# Or run locally
npm install
cp config/default.yaml config/local.yaml
npm run indexer
npm run api
Drips Wave Program
This repository participates in the Drips Wave Program — an on-chain funding mechanism that routes rewards directly to contributors who solve scoped GitHub issues.
How to Earn Rewards as a Contributor
Create a Drips account — Go to drips.network, connect your wallet (MetaMask or WalletConnect), and complete account setup.
Browse open issues — Check the Issues tab of this repo. Each issue is tagged with a complexity label:
complexity: trivial — Small fixes, docs, test coverage (~low reward)
complexity: medium — Feature additions, new parsers, API filter options (~mid reward)
complexity: high — Websocket support, Redis backend, backfill engine (~high reward)
Claim your issue — Comment on the issue you want to work on. The maintainer will assign it to you via Drips.
Submit a PR — Fork the repo, create a branch git checkout -b feat/your-feature, and open a PR referencing the issue number.
Get paid — Once the PR is merged and verified, rewards are streamed directly to your wallet via Drips.
Contribution Guide
Fork the repo and create a branch: git checkout -b feat/your-feature
Write tests for any new parsers or API routes
Open a PR with a clear description and link to the claimed issue
License
MIT