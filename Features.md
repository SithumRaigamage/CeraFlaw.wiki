# Features

The end-user manual is [`frontend/assets/manual.md`](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/frontend/assets/manual.md)
(also inside the app under **More > Operator Manual**).

| Area | What it does |
|---|---|
| Photo Spot-Check | Inspect one tile photo (JPEG, PNG, HEIC). A quality gate returns RETAKE for blurred, dark or tile-less photos and saves nothing. The backend accepts a supervisor override with a reason (V25); the app button for it is CF-2511, still open |
| Live Line Station | Annotated live feed, live counts per defect type, each defect counted once; a run that sees no frames is INCOMPLETE, never PASS |
| Verdicts | PASS, REVIEW, FAIL with stored rule version, thresholds and model checksum; REVIEW is resolved (or reopened) with a reason and a name |
| Batches | Normalised batch IDs, batch view with one disposition, grouped by station and shift; **merge** batches and **correct** a record's batch ID, logged |
| Operator, station, shift | Stored on every record; shift handoff with running runs (take over), open REVIEWs with age, incomplete runs and notes |
| Shift-end handoffs | Saved automatically when each shift ends, listed under **Saved at shift end** |
| Clock check | Dashboard warns when the station clock is more than 5 minutes off |
| History | Filters, CSV export, evidence photo, DEMO badge, **Mark as demo / production**, soft delete with 30-day restore |
| Dashboard | KPIs, verdict mix, defect Pareto, recent runs, shift handoff |
| Thresholds and alerts | Verdict thresholds are set in the app (**More > Verdict Thresholds**). Alert rules and alerts exist in the API (`/api/settings/alerts`, `/api/alerts`) and the app's API client, with no app screen yet |
| Backups | Nightly zip backup with verify and download; offline restore |
| Security | Optional API key with lockout, local-only CORS by default, DNS-rebinding guard, key kept in OS secure storage on the device |
