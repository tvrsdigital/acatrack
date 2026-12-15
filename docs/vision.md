# AcaTrack: project vision

A companion app for university students: appointments, tasks, habits, subjects and grades. Self-hosted first, cloud later.

This document describes **what** the app does and the order in which it is built. **How** each part is built is recorded in the architecture decisions in [`adr/`](adr/).

## Key decisions

| Topic | Choice |
| --- | --- |
| Audience | Any university student; v1 targets people with a home server (family, friends) |
| Platforms | Android first; desktop browser as well |
| App | React + TypeScript with Capacitor, local SQLite |
| Server | C# / ASP.NET Core |
| Where data lives | Server (source of truth) + local copy on each device |
| Offline | Reading **and editing** offline, syncing on reconnect |
| Users | Multiple users per server from v1 |
| Accounts | Open registration |
| Notifications | Local, scheduled on the device (appointments and deadlines) |
| Server distribution | Docker Compose, published on GitHub |
| Remote access | Later improvement; documented in the README for v1 |

## High-level architecture

```mermaid
flowchart LR
    phone["Android app<br/>(local SQLite)"]
    web["Web app<br/>(local copy)"]
    api["API<br/>ASP.NET Core"]
    db[("Server database")]

    phone <-- "sync when online" --> api
    web <-- "sync when online" --> api
    api --> db
```

Devices work on their local copy and exchange changes with the API when a connection is available. Only the API touches the server database.

## Phases

Six phases. Each one ends with something that works and can go into a portfolio. A phase only starts when the previous one is usable.

### Phase 0: Foundation (no production code)

Goal: settle the decisions that would force a rewrite if they changed later.

- [x] Choose the mobile tool (Expo or Capacitor) with a throwaway one-screen prototype: **Capacitor with SQLite**
- [x] Choose the backend language and framework: **C# with ASP.NET Core**
- [ ] Design the data model (entities and how each one relates to the user)
- [ ] Define the conflict resolution strategy for sync
- [x] Create the GitHub repository with a vision README

**Deliverable:** decision records + repository created.

### Phase 1: Self-hosted backend

Goal: a server that runs on any machine with Docker and serves multiple users securely.

- [ ] API with open registration, login and authentication
- [ ] Per-user isolation: nobody reads or changes another person's data
- [ ] API and database in separate containers, data in a volume
- [ ] Docker Compose that starts everything with one command
- [ ] Automated API tests (including isolation between users)
- [ ] GitHub CI running the tests on every push

**Deliverable:** server running on a home server, tested with an HTTP client.

### Phase 2: Client app, online only

Goal: the app talks to the server, still without offline support.

- [ ] First-run screen: server address
- [ ] Sign-up and login screens
- [ ] Settings: change the server address later
- [ ] Create, view, edit and delete tasks, appointments, subjects and grades
- [ ] Same codebase running in the desktop browser
- [ ] Light/dark theme in the chosen style (gruvbox/everforest)

**Deliverable:** APK installed on a phone + web version, using a self-hosted server.

### Phase 3: Offline and notifications

Goal: the app works without a connection and syncs on its own. This is the hardest phase.

- [ ] Local database on the device with a copy of the data
- [ ] Queue of changes made offline
- [ ] Sync on reconnect, applying the conflict strategy from Phase 0
- [ ] UI indicator: synced, pending, conflict
- [ ] Local notifications for appointments and deadlines, rescheduled when a deadline changes
- [ ] Tests for the conflict scenarios

**Deliverable:** edit offline on the phone, edit on the PC, reconnect and see everything consistent.

### Phase 4: Self-hosted release

Goal: other people can install it without help.

- [ ] GitHub release with the APK and the server version
- [ ] Compose ready for ZimaOS (with x-casaos metadata) and for plain Docker
- [ ] README for installation, updates and backup
- [ ] Remote access guide (HTTPS or VPN) for use outside the home
- [ ] Real use: the author and close friends for a few weeks, collecting problems

**Deliverable:** first public version (v1.0) on GitHub.

### Phase 5: Cloud and Play Store

Goal: any student can use it without a server of their own.

- [ ] Host the same backend on a cloud provider
- [ ] Default address in the app pointing to the cloud (with the option of a self-hosted server)
- [ ] Protection for open registration at scale (abuse, fake accounts)
- [ ] Privacy policy and handling of personal data (LGPD)
- [ ] Publish on the Play Store

**Deliverable:** app on the store.

## Open questions

Answer before the phase shown; each answer becomes an architecture decision record.

| Before phase | Question |
| --- | --- |
| 0 | When the same task is edited on two devices while offline, which version wins? The most recent one? Field by field? Does the user choose? |
| 0 | Which entities exist in v1, and how does each one relate to the user? |
| 1 | Open registration: can the server owner turn registration off after creating the family's accounts? |
| 1 | Does the first registered user become an administrator? Is there an administrator at all? |
| 1 | Which database on the server? |
| 2 | What happens if the user changes the server address and already has local data? |
| 3 | An item deleted on one device and edited on another: does it disappear or come back? |
| 3 | Notifications on the PC too, or only on the phone? |
| 5 | Who pays for the cloud when there are many users? |

## References

- [Capacitor Local Notifications](https://capacitorjs.com/docs/apis/local-notifications): notifications without a server
- [Capacitor with any web framework](https://capawesome.io/docs/blog/build-mobile-apps-with-any-web-framework-and-capacitor/)
- [Notification Triggers API](https://developer.chrome.com/docs/web-platform/notification-triggers): status of scheduled notifications in the browser
- [Docker: volumes](https://docs.docker.com/engine/storage/volumes/): data persistence
- [Docker: persisting container data](https://docs.docker.com/get-started/docker-concepts/running-containers/persisting-container-data/)
- [ZimaOS: custom app with Compose](https://shop.zimaspace.com/pages/zimaos-install-custom-docker-compose)
- [Immich: mobile app](https://docs.immich.app/features/mobile-app): a model of a client app for a self-hosted server
- [Immich: discussion on changing the server address](https://github.com/immich-app/immich/discussions/2335)
