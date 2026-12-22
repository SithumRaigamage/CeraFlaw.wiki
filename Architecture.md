# Architecture

Detail: [architecture overview](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/docs/architecture/overview.md),
[tech stack](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/docs/architecture/tech-stack.md),
[security architecture](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/docs/architecture/security-architecture.md).

```text
 camera / video / phone photo
        │
        ▼
 backend (Python, Flask on Waitress)                Flutter app
 ├─ worker thread: YOLO ─► tracker ─► line counter   (phone, desktop, web)
 ├─ verdict.py: the only place verdicts are made          │
 ├─ SQLite: inspections, notes, alerts, corrections,      │
 │  handoff snapshots, settings                           │
 ├─ schedulers: nightly backup, shift-end handoff         │
 └─ REST API /api/* (optional X-API-Key)  ◄──── HTTP ─────┘
```

| Part | Where |
|---|---|
| API routes | `backend/ceraflaw/app.py`, contract in [`docs/api/openapi.yaml`](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/docs/api/openapi.yaml) |
| Verdict rules | `backend/ceraflaw/verdict.py` ([ADR 0010](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/docs/architecture/adr/0010-verdict-rules.md)) |
| Database | `backend/ceraflaw/db.py` ([database doc and ER diagram](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/docs/data/database.md)) |
| Backups | `backend/ceraflaw/backup.py` ([ADR 0013](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/docs/architecture/adr/0013-backups.md)) |
| Shift-end handoffs | `backend/ceraflaw/handoff.py` |
| App screens | `frontend/lib/src/screens/` |

## Decision records

0001 record decisions · 0002 monorepo · 0003 Flask REST API · 0004 SQLite · 0005 Flutter
desktop · 0006 YOLO line counting · 0007 polling live view · 0008 branching model ·
0009 mobile-first hybrid · 0010 verdict rules · 0011 per-tile model gate · 0012 RF-DETR
and extended taxonomy · 0013 backups. Full list:
[ADR index](https://github.com/SithumRaigamage/CeraFlaw/blob/develop/docs/architecture/adr/README.md).
