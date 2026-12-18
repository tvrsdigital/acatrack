# 0003. Server database: PostgreSQL

- Status: accepted
- Date: 2026-12-18

## Context

The server stores the data of several users on the same instance, receives concurrent writes (several devices syncing at once) and runs in Docker on home servers, some of them ARM-based, and later in the cloud. The owner of a home server must be able to back up and restore the data easily.

## Options considered

1. **SQLite on the server.** No separate container and a single file to back up. It allows only one writer at a time, which becomes a bottleneck when many devices sync, and it does not reflect what is used in production systems.
2. **SQL Server.** The most common pairing with .NET. Its Linux container images do not run on ARM, the image is large, and the free edition has limits.
3. **PostgreSQL.** Open source, handles concurrent writes well, has an official Docker image for x86 and ARM, a mature .NET driver (Npgsql) for Entity Framework Core, and is offered by every cloud provider.

## Decision

PostgreSQL, using the official Docker image pinned to a major version (for example `postgres:18`). Backups use `pg_dump`.

## Consequences

- Positive: the same database at home and in the cloud (Phase 5); real concurrency for sync; widely used in the job market; integration tests can run against a real PostgreSQL with Testcontainers.
- Negative: one more container to run and update; a major version upgrade requires a dump and restore, which must be documented in the upgrade guide (Phase 4).
