# Email Spam Detection Agent — Specification (v2.0)

> **Status:** ✅ Implemented & Running  
> **Stack:** Python 3.11 · FastAPI · Scikit-Learn · SQLAlchemy · Jinja2  
> **Last updated:** 2026-03-03

---

## 1. Architecture Overview

```mermaid
flowchart TB
  subgraph Client
    UI[Browser Dashboard\nGlassmorphism UI]
  end

  subgraph FastAPI_App["FastAPI App (main.py)"]
    Root["GET / → index.html"]
    TriageFile["POST /ui/triage_file\n(.eml .pdf .json .txt .msg)"]
    Triage["POST /triage\n(raw text)"]
    Explain["POST /explain"]
    Feedback["POST /feedback"]
    Policy["POST /policy"]
    Report["GET /report"]
  end

  subgraph Agent_Layer["Agent Layer (tools.py + orchestrator.py)"]
    Classifier["call_classify_api()\n→ External Transformer API\n→ Fallback: Local TF-IDF + LR"]
    Explainer["generate_explanation()"]
    Questions["determine_clarification_questions()"]
  end

  subgraph Persistence["Persistence (SQLAlchemy)"]
    AuditLog[audit_log table]
    FeedbackLog[feedback_log table]
  end

  UI --> TriageFile & Triage
  TriageFile --> Triage
  Triage --> Classifier --> Explainer
  Triage --> AuditLog
  Feedback --> FeedbackLog
  UI --> Explain & Feedback & Policy & Report
```

---

## 2. Classification Routing & Feature Flags

### 2.1 Probability Thresholds

| Probability (p) | Action | Feature Flag |
|---|---|---|
| `p >= 0.80` | **QUARANTINE** | `high_confidence_spam` |
| `0.20 < p < 0.80` | **UNCERTAIN** → review queue | `uncertain_band` |
| `p <= 0.20` | **DELIVER** | `high_confidence_ham` |

> [!IMPORTANT]
> These flags are **mutually exclusive** and determined **solely by probability**, not by the model's binary label. A p=0.82 email gets `high_confidence_spam`; a p=0.89 email gets `uncertain_band`.

### 2.2 Classifier Unavailability

If the external Transformer API is unreachable **and** local model files are missing:

```json
{
  "action": "CLASSIFIER_UNAVAILABLE",
  "features_top": ["api_connection_error", "models_missing"],
  "model_version": "fallback-0.1"
}
```
- This is a **distinct error state**, not classified as uncertain.
- Such emails are **not** enqueued to the active-learning queue.

---

## 3. API Endpoints

| Method | Path | Tool Schema | Description |
|---|---|---|---|
| `GET` | `/` | — | Renders interactive HTML dashboard |
| `POST` | `/ui/triage_file` | `triage_file_upload` | Multi-format file ingestion → calls `/triage` |
| `POST` | `/triage` | `triage_email` | Core classification + audit logging |
| `POST` | `/explain` | `explain` | Retrieves explanation for `email_id` |
| `POST` | `/feedback` | `collect_feedback` | User correction → active-learning queue |
| `POST` | `/uncertain` | `handle_uncertain` | Returns AI-generated clarifying questions |
| `POST` | `/policy` | `apply_policy` | Allowlist/blocklist dispatch |
| `GET` | `/report` | `weekly_report` | Drift metrics + performance summary |

### Supported File Types (`/ui/triage_file`)
`.pdf` · `.json` · `.eml` · `.txt` · `.msg` · any plain-text fallback

---

## 4. Response Schema (`TriageResponse`)

```python
class TriageResponse(BaseModel):
    action: str            # QUARANTINE | DELIVER | UNCERTAIN | CLASSIFIER_UNAVAILABLE
    email_id: str          # UUID (from Message-ID header or auto-generated)
    explanation: str       # Human-readable verdict
    spam_probability: float  # 0.0 – 1.0
    features: list[str]    # e.g. ["high_confidence_spam", "local_tf_idf_inference"]
```

### Example Responses

```json
// p = 0.96 → QUARANTINE
{
  "action": "QUARANTINE",
  "spam_probability": 0.96,
  "features": ["high_confidence_spam", "local_tf_idf_inference"],
  "explanation": "High confidence spam (96.0%). Top signals: high_confidence_spam."
}

// p = 0.89 → UNCERTAIN (NOT high_confidence_spam)
{
  "action": "UNCERTAIN",
  "spam_probability": 0.89,
  "features": ["uncertain_band", "local_tf_idf_inference"],
  "explanation": "Uncertain classification (89.0%). Routed for review."
}

// p = 0.10 → DELIVER
{
  "action": "DELIVER",
  "spam_probability": 0.10,
  "features": ["high_confidence_ham", "local_tf_idf_inference"],
  "explanation": "High confidence ham (10.0%). Safe to deliver."
}

// p = 0.11 → UNCERTAIN (NOT high_confidence_ham)
{
  "action": "UNCERTAIN",
  "spam_probability": 0.11,
  "features": ["uncertain_band", "local_tf_idf_inference"],
  "explanation": "Uncertain classification (11.0%). Routed for review."
}
```

---

## 5. ML Model Strategy

### Primary: External Transformer API
- Target: Fine-tuned `RoBERTa-base` or `DeBERTa-v3`
- Called via `POST {CLASSIFIER_API_URL}` with `timeout=2.0s`
- Configured via `.env`: `CLASSIFIER_API_URL`, `FEEDBACK_API_URL`, `POLICY_API_URL`

### Fallback: Local Scikit-Learn Pipeline
Loaded from `vectorizer.pkl` + `model.pkl` if external API is unreachable.

```python
# tools.py (simplified)
text = body_text + " " + subject
X = vectorizer.transform([text])
prob = classifier.predict_proba(X)[0][1]

# Feature flags based strictly on probability:
if prob >= 0.80:   features.append("high_confidence_spam")
elif prob <= 0.20: features.append("high_confidence_ham")
else:              features.append("uncertain_band")
```

---

## 6. Data Persistence

### `audit_log` table
| Column | Type | Description |
|---|---|---|
| `email_id` | String (PK) | Message-ID or UUID |
| `decision` | String | QUARANTINE / DELIVER / UNCERTAIN |
| `confidence` | Float | `spam_probability` value |
| `explanation` | Text | Full explanation string |
| `timestamp` | DateTime | UTC time of decision |

### `feedback_log` table
| Column | Type | Description |
|---|---|---|
| `email_id` | String | Reference to `audit_log` |
| `corrected_label` | String | SPAM or HAM |
| `reason` | Text | Free-text reason |
| `user_id` | String | Who submitted the correction |
| `timestamp` | DateTime | UTC time of feedback |

Database defaults to **SQLite** (`./spam_agent.db`) · configurable to Postgres via `DATABASE_URL` env var.

---

## 7. Folder Structure

```text
spam_agent/
├── app/
│   ├── main.py                # FastAPI entrypoint — all endpoints
│   ├── agent/
│   │   ├── orchestrator.py    # generate_explanation(), clarification_questions()
│   │   └── tools.py           # call_classify_api(), call_feedback_api(), call_policy_api()
│   ├── parsing/
│   │   └── email_parser.py    # MIME/HTML stripping, PII redaction stubs
│   ├── db/
│   │   ├── database.py        # SQLAlchemy engine + get_db() dependency
│   │   └── crud.py            # log_audit_decision(), log_feedback()
│   ├── models/
│   │   └── schemas.py         # Pydantic: TriageRequest/Response, FeedbackRequest, etc.
│   └── templates/
│       └── index.html         # Glassmorphism dashboard with probability meter + feature table
├── vectorizer.pkl              # TF-IDF vectorizer (local fallback model)
├── model.pkl                   # Logistic Regression classifier (local fallback)
├── requirements.txt
└── .env                        # CLASSIFIER_API_URL, FEEDBACK_API_URL, DATABASE_URL
```

---

## 8. Interactive UI Features

The browser dashboard (`/`) provides:
- **Drag-and-drop file upload** supporting `.eml`, `.pdf`, `.json`, `.txt`, `.msg`
- **Probability Meter** — gradient progress bar (green → red) showing `spam_probability`
- **Feature Table** — displays each detected feature flag with icons and descriptions
- **Feedback Form** — allows analysts to submit label corrections inline
- **Verdict Badge** — colour-coded action card (QUARANTINE / UNCERTAIN / DELIVER)

---

## 9. Agent State Machine

```mermaid
stateDiagram-v2
    [*] --> EmailReceived
    EmailReceived --> Parsing : triage_email(email_raw)
    Parsing --> ClassifierCall : POST /classify (2s timeout)

    ClassifierCall --> LocalFallback : API unavailable + models exist
    ClassifierCall --> ErrorState : API unavailable + models missing
    ClassifierCall --> Routing : Success

    LocalFallback --> Routing

    Routing --> Quarantine : p >= 0.80
    Routing --> Deliver : p <= 0.20
    Routing --> Uncertain : 0.20 < p < 0.80

    ErrorState --> [*] : Returns CLASSIFIER_UNAVAILABLE (no AL enqueue)

    Uncertain --> UserReview : handle_uncertain(email_id)
    UserReview --> Deliver : Feedback = HAM (POST /feedback)
    UserReview --> Quarantine : Feedback = SPAM (POST /feedback)

    Quarantine --> AuditLogged
    Deliver --> AuditLogged
    AuditLogged --> PolicyUpdate : apply_policy(sender)
    AuditLogged --> ExplanationRequested : explain(email_id)
    ExplanationRequested --> AuditLogged
    PolicyUpdate --> [*]
```

---

## 10. Safety & Privacy

1. **No Third-Party PII Leakage** — Raw email content never sent to public LLM APIs.
2. **PII Scrubbing** — `email_parser.py` strips SSNs, addresses, credit cards before explanation generation.
3. **Least Privilege** — Policy API credentials scoped to sender/domain only; bulk domain policies (e.g. `@gmail.com`) require human approval.
4. **Encryption at Rest** — Audit database volume must be encrypted; row-level encryption recommended for `body_text`.
5. **Report Anonymization** — `GET /report` exposes only aggregated domain-level patterns, not individual senders.
