# Gaming Platform

Monorepo foundation for a provider-integrated gaming platform.

## Workspace map

- `apps/player-web` — player-facing site
- `apps/admin-web` — operator back office
- `apps/api` — HTTP API and provider callbacks
- `apps/realtime` — WebSocket gateway
- `apps/workers` — background jobs and settlement processing
- `packages/*` — shared domain and platform modules
- `integrations/*` — isolated external-provider adapters
- `infra/*` — local and production infrastructure
- `tests/*` — contract, integration, end-to-end, and security tests

Real-money mode, payments, and production provider connections remain disabled until the operator supplies the required specifications and approvals.

