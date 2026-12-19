# orders-api

Order management API

Created from the Forge `nestjs-service` golden path. Owned by `platform`, part of the
`forge` system.

## Endpoints

| Path | Auth | Purpose |
|---|---|---|
| `GET /healthz` | none | Liveness: the process is up |
| `GET /readyz` | none | Readiness: 503 until PostgreSQL answers |
| `GET /metrics` | none | Prometheus metrics (`http_requests_total`, `http_request_duration_seconds`) |
| `GET /openapi.json`, `GET /docs` | none | OpenAPI document and Swagger UI |
| `GET /items`, `GET /items/{id}` | role `orders-api:read` | Example resource |
| `POST /items`, `PUT /items/{id}`, `DELETE /items/{id}` | role `orders-api:write` | Example resource |

## Authentication

Send a Keycloak access token from realm `forge` as `Authorization: Bearer <token>`. The service
checks the signature against the realm JWKS, the issuer, the expiry, and that the token was
issued for client `orders-api` (`aud` contains it, or `azp` equals it).

Roles are read from the token's `resource_access.orders-api.roles` (client roles, the
Keycloak default) and `realm_access.roles` (realm roles).

## Environments

| Environment | URL | Namespace |
|---|---|---|
| dev | <https://orders-api.dev.forge.localtest.me> | `platform-dev` |

Deployments are driven by Argo CD from `dev-forge-tiger/forge-gitops` (`dev/orders-api/`).
CI writes the image tag there after every build on `main`.

## Configuration

| Variable | Default | Notes |
|---|---|---|
| `PORT` | `8080` | |
| `LOG_LEVEL` | `info` | `fatal` … `trace`, `silent` |
| `OIDC_ISSUER_URL` | | Keycloak realm URL |
| `OIDC_AUDIENCE` | | Keycloak client ID (`orders-api`) |
| `DATABASE_URL` | | From Secret `orders-api-db-app` (CloudNativePG) |

## Database

PostgreSQL is a CloudNativePG cluster `orders-api-db` created by the Helm chart. The
schema lives in `prisma/schema.prisma`; migrations in `prisma/migrations/` are applied by the
`migrate` init container before each new version starts.
