# AcaTrack

A companion app for university students: appointments, tasks, habits, subjects and grades.

> **Status:** Phase 0 (Foundation). Design decisions are being recorded; there is no production code yet.

## Planned features

- Appointments and deadlines, with local notifications
- Tasks and habits
- Subjects with weighted grade averages, including the grade still needed on the next exam
- Works offline and syncs when the connection comes back
- Self-hosted: one server for family and friends, with an account for each person

## Getting started

Not available yet. Installation with Docker Compose arrives in Phase 1.

## Tech stack

| Layer | Technology |
|---|---|
| App | React + TypeScript + Capacitor (Android and web), local SQLite |
| Server | C# / ASP.NET Core, PostgreSQL |
| Deployment | Docker Compose |

## Documentation

Architecture decisions are recorded in [`docs/adr/`](docs/adr/).

## Roadmap

0. Foundation: decisions, data model, sync strategy
1. Self-hosted backend
2. Client app (online only)
3. Offline mode and notifications
4. Self-hosted release (v1.0)
5. Cloud hosting and Play Store

## License

[AGPL-3.0](LICENSE)
