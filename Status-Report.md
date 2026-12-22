# Status report

**Date:** 22 December 2026 · **Latest release:**
[v1.1.0](https://github.com/SithumRaigamage/CeraFlaw/releases/tag/v1.1.0) (macOS,
Windows, Linux and backend archive)

## Summary

Sprint 1 (MVP+, "a verdict you can sell") is **complete**: every Must story, CF-2502
and CF-2504 to CF-2509, is done on the backend and in the app, with tests at phone
(390x844) and desktop (1400x1000) sizes. All open pull requests were brought up to date,
fixed and merged into `develop`.

| Check on `develop` | Result |
|---|---|
| Backend `ruff check` and `ruff format --check` | Clean |
| Backend tests | 262 passed |
| App `dart format` and `flutter analyze` | Clean |
| App tests | 228 passed |
| OpenAPI spec (`openapi-spec-validator`) | Valid |
| Markdown lint | 0 issues |
| CI (backend, frontend, Docker, docs, links) | Green |

## Work completed on 22 December 2026

| Pull request | What it did |
|---|---|
| #53 | ML tooling: split checks and freezing, imbalance warnings, balanced augmentation, Core ML / LiteRT export |
| #52 | Sprint 1 app screens. Fixed before merge: `ruff format` failure, and a handoff bug where an open REVIEW's age was counted from when the row was saved instead of its own shift |
| #54 | Nightly backups with offline restore (CF-2308), live-run reliability |
| #55 | STRIDE security hardening, photo gate fix for white and cream tiles, release QA |
| #56 | Closed Sprint 1: batch merge and batch ID correction, Mark as demo / production, station clock-drift warning, handoffs saved at each shift end (`GET /api/handoffs`) |

## Release v1.1.0

| Step | Result |
|---|---|
| #57 version bump to 1.1.0 and changelog | Merged |
| Backend release checklist (real `model_n.pt`, sample video) | Health 1.1.0; run counted 1 line/crack and saved as REVIEW; backup, verify and offline restore OK |
| #58 `develop` -> `main` | Merged, tagged `v1.1.0` |
| First release run | Linux build failed: `libsecret-1-dev` missing for the secure storage plugin |
| #59 hotfix into `main`, #60 back into `develop` | Merged; tag moved to the fixed commit (no release had been published) |
| Second release run | All builds passed; release published |
| macOS build check | Archive intact, version 1.1.0 (build 2), universal binary (Intel and Apple Silicon) |

## Sprint 1 stories

| Story | Status |
|---|---|
| CF-2501 One verdict engine with stored provenance | Done |
| CF-2502 Never report PASS for a photo or run that was not inspected | Done |
| CF-2503 Resolve REVIEW results | Done |
| CF-2504 Normalised batch IDs and a batch view | Done |
| CF-2505 Operator, station and shift on every record | Done |
| CF-2506 Shift handoff summary | Done |
| CF-2507 Evidence and demo separation | Done |
| CF-2508 Protect history from loss | Done |
| CF-2509 API key for station access | Done |
| CF-2308 Back up and restore the history | Done |

## What is still open

The 2.0 backlog has 133 stories across 15 epics. Sprint 1 was the first slice; most of
the rest is planned for later sprints (see [[Roadmap and Backlog]]).

- **Needs real data, not only code:** CF-1402 defect taxonomy, CF-1408 frozen test set,
  CF-1411 augmentation, CF-1502 evaluation against the frozen test set. The tooling is
  built; labelled plant photos are needed to finish them. The YOLO11/YOLO26 upgrade is
  gated on mAP50 >= 0.80.
- **Sprint 1 Should / Could still open:** CF-2511 RETAKE override button in the app
  (the backend already supports it), CF-305 defect limit banner and sound, CF-1209
  barcode / QR batch scan.
- **Sprint 2 Must:** CF-2510 licence and store readiness (Ultralytics weights are
  AGPL-3.0 unless a commercial licence is bought; this blocks sale), CF-1007 ship the
  backend with the desktop app.
- **Dependabot #37 (numpy >= 2.5.5) is not merged:** numpy 2.5 needs Python 3.12 or
  later, and CeraFlaw supports and tests on Python 3.11, so CI cannot install it.
  Merge it only after deciding to drop Python 3.11.
## Risks

| Risk | Impact | Mitigation |
|---|---|---|
| Model licence (AGPL-3.0) | Cannot sell closed builds | Decide in CF-2510 (commercial licence, AGPL release or another detector), record an ADR |
| Small real-world dataset | Accuracy on plant tiles not yet proven | Collect and label plant photos (dataset plan), freeze the test set |
| Station clock drift | Shifts and handoffs filed under the wrong shift | Dashboard warning when off by more than 5 minutes (new) |
