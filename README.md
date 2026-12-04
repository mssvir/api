# MSSV API — Official Developer Documentation

[![Website](https://img.shields.io/badge/Website-www.mssv.ir-0b7285)](https://www.mssv.ir)
[![API](https://img.shields.io/badge/API-api.mssv.ir%2Fv1-2f9e44)](https://api.mssv.ir/v1/)
[![License](https://img.shields.io/badge/License-Apache--2.0-blue)](LICENSE)

Official English documentation and OpenAPI specification for the **MSSV API**.

MSSV provides hosting and service-management automation through a versioned Machine API. The API can be used to integrate customer systems with MSSV for account information, products, orders, hosted services, billing, wallet history, support tickets, team management, account security, and verification workflows.

MSSV also exposes a deliberately small unauthenticated Radio read surface on the same API hostname. It is separate from the versioned Machine API and publishes public endpoint filenames, named station directory, live listener snapshots and historical public counts.

**Official website:** [www.mssv.ir](https://www.mssv.ir)

**API hostname:** `https://api.mssv.ir`

**Machine API base URL:** `https://api.mssv.ir/v1/`

## Documentation

- [Getting started](docs/getting-started.md)
- [Authentication and scopes](docs/authentication.md)
- [API reference](docs/api-reference.md)
- [TeaSpeak and Radio service extensions](docs/service-extensions.md)
- [Public Radio API](docs/radio-public.md)
- [Errors and idempotency](docs/errors.md)
- [Versioning policy](docs/versioning.md)
- [cURL examples](examples/curl.md)
- [OpenAPI 3.1 Machine API production specification](openapi/openapi.yaml)
- [OpenAPI 3.1 Public Radio specification](openapi/radio-public.json)
- [Changelog](CHANGELOG.md)
- [Security policy](SECURITY.md)

## Quick start

Create a Machine API token from [Machine API token management](https://my.mssv.ir/machine-users/), assign at least one allowed IPv4/IPv6 address or CIDR range to that token, then send it as a Bearer token from an allowed source address:

```bash
curl -sS https://api.mssv.ir/v1/me \
  -H 'Authorization: Bearer YOUR_MSSV_API_TOKEN' \
  -H 'Accept: application/json'
```

A successful response uses JSON and includes `"ok": true`.

The public Radio read APIs do not use Machine API authentication:

```bash
curl -sS https://api.mssv.ir/radio/endpoints
curl -sS https://api.mssv.ir/radio/listeners
curl -sS https://api.mssv.ir/radio/directory
curl -sS 'https://api.mssv.ir/radio/history?range=24h'
```

See [Public Radio API](docs/radio-public.md) for the intentionally minimal response contracts.

## API security model

The authenticated Machine API currently uses:

- a dedicated `api.mssv.ir` hostname using verified HTTPS
- Bearer-token authentication
- fine-grained permission scopes
- mandatory per-token IPv4/IPv6 allowlists, including CIDR ranges
- validated source-IP enforcement
- an aggregate edge allowlist in Nginx plus an exact token-to-IP check in the API application
- no MSSV Machine API requests-per-minute limiter
- account ownership checks for customer resources
- `Idempotency-Key` protection on supported state-changing operations
- JSON responses
- versioned paths under `/v1/`

Customers can update the allowed IP/CIDR list for an active Machine API token from [Machine API token management](https://my.mssv.ir/machine-users/). Origin allowlist reconciliation is automatic.

The unauthenticated public Radio read surface is deliberately data-minimized: it does not publish customer, service, node, whitelisted-IP, custom-domain, protocol, or infrastructure metadata.

## Public API scope

This repository documents both the public customer-facing Machine API and the intentionally minimal public Radio read APIs. Internal MSSV control-plane, node-agent, administrative, infrastructure and production-only interfaces are intentionally excluded.

The current **53-operation Machine API Production contract** in `openapi/openapi.yaml` consists of 41 base operations plus 12 accepted TeaSpeak/Radio service operations. The four unversioned public Radio reads are documented separately and do not change that 53-operation Machine API count.

## Website and account access

For MSSV services and current product information, visit **[www.mssv.ir](https://www.mssv.ir)**. For account access and API token management, use the [MSSV client area](https://my.mssv.ir/).

## Source of truth

This repository is the canonical public API documentation surface and is maintained against the accepted MSSV Production implementation in `mssvir/mssv_private`. The Machine API contract is **53 operations**; public Radio reads are documented separately. Documentation must match Production before an API-affecting release is considered complete. Public Radio documentation was reconciled with accepted Core 11.0.33 on 2026-12-04; the Machine API contract remains separately versioned.

## Current-contract-only policy

Approved API changes replace the previous contract. MSSV does not retain backward-compatibility aliases, legacy request/response fields, fallback paths, deprecated duplicate endpoints or alternate preview specifications unless an explicit exception is approved. Git history preserves prior contracts; `main` documents only the current Production API.

## License

Documentation, examples and the OpenAPI specification in this repository are licensed under the [Apache License 2.0](LICENSE).
