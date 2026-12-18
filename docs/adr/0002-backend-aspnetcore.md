# 0002. Server: C# with ASP.NET Core

- Status: accepted
- Date: 2026-12-18

## Context

The server exposes an HTTP API used by the Android and web apps, handles authentication for multiple users, and runs in Docker on home servers (and later in the cloud). The developer wants to use this project to go deeper in a language that is in demand in the local job market.

## Options considered

1. **Node.js with TypeScript.** The same language as the app, which would allow sharing types and code between client and server. Large ecosystem, but it would not add a second language to the developer's experience.
2. **C# with ASP.NET Core.** A mature, fast framework with authentication (ASP.NET Core Identity), data access (Entity Framework Core) and testing tools built in or officially supported. C# is one of the languages most requested in job openings the developer is targeting.

## Decision

C# with ASP.NET Core on **.NET 10 (LTS, supported until November 2028)**, using Minimal APIs. The main reason is career-driven: building a complete, tested backend in C# is the learning goal of this project.

## Consequences

- Positive: strong typing on the server, official tooling for authentication, database migrations and integration tests; small, efficient Docker images.
- Negative: two languages in the repository (C# and TypeScript), so types and business rules shared by app and server (such as the grade calculation) must be kept in sync. This is mitigated by contract files in `spec/` and by generating the app's API types from the server's OpenAPI description.
