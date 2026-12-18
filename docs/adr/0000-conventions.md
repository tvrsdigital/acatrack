# 0000. Project conventions

- Status: accepted
- Date: 2026-12-18

## Context

AcaTrack is developed by one person, as a portfolio and learning project, and will be published on GitHub for other people to install. Consistent rules are needed before any code exists, so that history, documentation and releases stay readable as the project grows.

## Decision

1. **Language.** Everything in the repository is in English: code, user interface, commit messages and documentation. A pt-BR translation of the interface comes later, through internationalization.
2. **Repository layout.** One monorepo with `server/`, `app/`, `spec/`, `deploy/` and `docs/`. App and server share one version and one tag.
3. **Commits.** [Conventional Commits](https://www.conventionalcommits.org/): `<type>(<scope>): <summary>`, imperative and lowercase. Types: `feat`, `fix`, `test`, `refactor`, `docs`, `build`, `ci`, `chore`, `style`, `perf`. Scopes: `server`, `app`, `sync`, `auth`, `grading`, `deploy`, `docs`, `ci`, `github`.
4. **Branches and pull requests.** `main` is protected and always works. Every change goes through a pull request from a branch named `<type>/<issue>-<summary>`, merged with squash.
5. **Versions.** [Semantic Versioning](https://semver.org/). `0.x` until the first public release (`v1.0.0`, Phase 4). Changes are recorded in `CHANGELOG.md` following [Keep a Changelog](https://keepachangelog.com/).
6. **Documentation.** Organized by [Diátaxis](https://diataxis.fr/): `docs/guides/` (how-to), `docs/reference/`, `docs/explanation/`, and the README as the tutorial. Decisions are recorded as ADRs in `docs/adr/`; an accepted ADR is never edited, only superseded by a new one.

## Consequences

- Positive: the history explains itself, releases and the changelog can be generated from commit types, and the project reads as a team project.
- Negative: more ceremony than a solo project strictly needs (a pull request even for a one-line fix).
- The pt-BR study notes live outside the repository.

