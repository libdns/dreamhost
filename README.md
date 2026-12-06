DreamHost for [`libdns`](https://github.com/libdns/libdns)
=======================

[![Go Reference](https://pkg.go.dev/badge/test.svg)](https://pkg.go.dev/github.com/libdns/dreamhost)

This package implements the [libdns interfaces](https://github.com/libdns/libdns) for [DreamHost](https://www.dreamhost.com/), allowing you to manage DNS records.

# Configuration
This provider expects the following configuration:
 * api_key - a DreamHost API key created on the panel's **API Keys** page with the
   **DNS** scope set to **Full Access** (<https://panel.dreamhost.com/?tree=api.dashboard>).

Keys minted for the retired `api.dreamhost.com/<cmd>.cmd` API do not work; DreamHost
turned that API off on 2026-11-22 (it now answers `unsupported_api_version`) and its
keys with it. See <https://developers.dreamhost.com/> for the v1 reference.

# Notes
 * Requests use the v1 REST endpoints (`GET|POST|DELETE /v1/dns/{domain}`,
   `GET /v1/tasks/{id}`) with `Authorization: Bearer <api_key>`.
 * v1 applies DNS writes asynchronously: the API returns `202` plus a task id, and the
   record exists only once that task reports `success`. Writes here poll the task before
   returning, and carry an `Idempotency-Key` that stays stable across the bounded
   retries of `429`/`5xx`, so a retry cannot double-apply a change.
 * Record TTLs are ignored: v1 has no TTL field in its record input (the panel owns the
   zone TTL), and `GetRecords` returns TTL 0.
 * Supported types: `A`, `AAAA`, `TXT`, `CNAME`, `ALIAS`, `NS`, `PTR`, `MX`, `SRV`, `CAA`;
   anything else returns an explicit error instead of being sent and dropped.
