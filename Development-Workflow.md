# Development workflow

Detail: [CONTRIBUTING.md](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/CONTRIBUTING.md),
[test strategy](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/docs/testing/strategy.md),
[release process](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/docs/operations/release-process.md),
[ADR 0008 branching](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/docs/architecture/adr/0008-branching-model.md).

## Branches

- Branch off `develop` with `feature/`, `fix/`, `chore/` or `docs/`, and open a
  pull request into `develop`. Never commit to `main` or `develop` directly.
- Commits follow Conventional Commits: `feat(backend): ...`, `fix(app): ...`, `docs: ...`.
- A release is a `develop` -> `main` pull request plus a `vX.Y.Z` tag. The release
  workflow builds the desktop apps and a backend archive.

## Checks before a pull request

```bash
cd backend && ruff check . && ruff format --check . && python -m pytest
cd frontend && dart format lib test && flutter analyze && flutter test
npx markdownlint-cli2 "**/*.md"
```

CI runs the same checks plus a Docker build, OpenAPI validation and a link check. The
**CI passed** job must be green before merging.

## Definition of done

- Every behaviour change has a test; failing tests are fixed, never skipped.
- UI changes are tested at 390x844 and 1400x1000.
- Docs change in the same pull request: API change -> OpenAPI, API README, Dart client,
  `FakeBackend`; schema change -> guarded migration, upgrade test, database doc;
  user-visible change -> `CHANGELOG.md`; story finished -> status in the backlog.
- Versions in `backend/ceraflaw/__init__.py`, `frontend/pubspec.yaml` and the changelog
  stay equal.
