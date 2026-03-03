# Two-Agent Split — Implementation Plan

## Overview

Two completely separate, self-contained projects in `Fintech/`:

```
Fintech/
├── spam_agent_personal/    ← Gmail + SQLite + local ML  (this session's new build)
└── spam_agent_company/     ← On-prem Docker + Postgres  (refactored from spam_agent/)
```

> [!IMPORTANT]
> The existing `spam_agent/` folder is the **source** — its code is reorganised into the two new folders. Neither project imports from the other.

---

## Project 1: `spam_agent_personal/`

**For:** Personal Gmail inbox, demo, portfolio, local laptop

### Folder structure
```
spam_agent_personal/
├── app/
│   ├── main.py                  # FastAPI: /triage /feedback /audit/{id} /health
│   ├── imap_watcher.py          # Gmail IMAP poller (Quarantine / Review labels)
│   ├── features/
│   │   └── extractors.py        # URL risk, Reply-To mismatch, urgency score
│   ├── parsing/
│   │   └── email_parser.py      # MIME/HTML → text + SHA-256 hashes
│   ├── ml/
│   │   ├── model.py             # Load calibrated model, safe guard MODEL_NOT_LOADED
│   │   └── train.py             # Retrain from data/ folder + DB labels → model_registry/
│   ├── db/
│   │   ├── models.py            # SQLAlchemy ORM: AuditLog, FeedbackLog, RetrainQueue
│   │   ├── session.py           # engine + get_db()
│   │   └── crud.py              # All CRUD ops
│   ├── models/
│   │   └── schemas.py           # Pydantic schemas
│   └── templates/
│       └── index.html           # Dashboard UI
├── model_registry/              # Versioned .pkl files
├── data/spam/ data/ham/         # Seed corpus folders (SpamAssassin)
├── requirements.txt
├── .env.example
├── Dockerfile
├── docker-compose.yml           # agent only (SQLite volume)
└── README.md
```

### Key specs
| Item | Value |
|---|---|
| Thresholds | p ≥ 0.90 → QUARANTINE · p ≤ 0.10 → DELIVER · else UNCERTAIN |
| ML | TF-IDF (word+char ngrams) + LinearSVC + `CalibratedClassifierCV` |
| DB | SQLite (default), switchable to Postgres via `DATABASE_URL` |
| Gmail labels | `GMAIL_LABEL_QUARANTINE` · `GMAIL_LABEL_REVIEW` via IMAP COPY+DELETE |
| Body storage | SHA-256 hash only (`STORE_BODY_TEXT=false`) |
| Retrain | `python -m app.ml.train` — outputs to `model_registry/` |

---

## Project 2: `spam_agent_company/`

**For:** Internal corporate server, Docker-based, multi-user, Postgres

### Folder structure
```
spam_agent_company/
├── app/
│   ├── main.py                  # FastAPI: /triage /feedback /audit/{id} /health /webhook /policy /report
│   ├── imap_watcher.py          # Generic IMAP watcher + SMTP analyst alerts
│   ├── features/
│   │   └── extractors.py        # URL risk + corporate domain checks
│   ├── parsing/
│   │   └── email_parser.py      # MIME/HTML parser
│   ├── ml/
│   │   └── model.py             # Loads from model_registry/ or classifier-api
│   ├── db/
│   │   ├── models.py            # Full ORM with Postgres support
│   │   ├── session.py
│   │   └── crud.py
│   ├── models/
│   │   └── schemas.py
│   └── templates/
│       └── index.html           # Full dashboard with feedback form
├── classifier_api/              # Standalone ML inference microservice
│   ├── main.py
│   ├── Dockerfile
│   └── requirements.txt
├── model_registry/
├── requirements.txt
├── .env.example
├── Dockerfile
├── docker-compose.yml           # agent-api + classifier-api + postgres
└── README.md
```

### Key specs
| Item | Value |
|---|---|
| Thresholds | p ≥ 0.90 → QUARANTINE · p ≤ 0.10 → DELIVER · else UNCERTAIN |
| ML | Same calibrated pipeline as personal, served via `classifier-api` container |
| DB | PostgreSQL (required for company) |
| IMAP | Generic IMAP (any provider) + SMTP analyst email alerts on QUARANTINE/UNCERTAIN |
| Webhooks | `POST /webhook` — for Postfix/Exchange push |
| Policy | `POST /policy` — allowlist/blocklist management |
| Docker | 3 containers: `agent-api` + `classifier-api` + `postgres` |

---

## Verification Plan

### Personal agent
```bash
cd spam_agent_personal
python -m uvicorn app.main:app --port 8000 --reload
python test.py          # boundary tests
open http://localhost:8000/docs
```

### Company agent
```bash
cd spam_agent_company
docker compose up --build -d
curl http://localhost:8000/health
open http://localhost:8000/docs
```
