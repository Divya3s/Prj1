 
# AI-Powered SOC & Web Threat Intelligence Dashboard

An end-to-end **Security Operations Center (SOC) & Threat Intelligence web application** built with **Python, Django, Machine Learning, and AI/LLM**. It ingests web server and authentication logs, detects suspicious patterns and anomalies, assigns a risk score to reduce alert fatigue, and generates human-readable incident summaries with actionable remediation steps.

---

## Key Features

- **Log Ingestion & Parsing:** Parses web server (Nginx/Apache) and authentication logs via file upload or REST API endpoints.
- **Rule-Based & Signature Threat Detection:** Identifies brute-force login attempts, suspicious request rates, SQLi/XSS-like payloads, and repeated failed access patterns.
- **Machine Learning Anomaly Scoring:** Uses ML models (such as Isolation Forest / Random Forest) to compute an anomaly/risk score on traffic spikes, unusual access timing, and behavioral deviations.
- **AI Incident Triage & Remediation Copilot:** Generates plain-language incident summaries, likely attack vectors, and defensive actions (rate limits, IP blocks, auth hardening) for high-risk alerts.
- **Role-Based Access Control (RBAC) & Auditability:** Separates viewer, analyst, and admin permissions, while logging alert status changes and analyst decisions.
- **Security-First Web Architecture:** Implements environment-based secret management, input validation, CSRF/session protections, and background task processing.

---

## Architecture Overview

```text
[Log Sources: Web / Auth Logs]
              │
              ▼
   [Django REST / Web Layer]
     ├── Auth & RBAC
     ├── Input Validation & Rate Limiting
     └── Alert & Case Management UI
              │
     ┌────────┴────────┐
     ▼                 ▼
[ML Scoring Engine]  [Async Queue: Celery + Redis]
(Anomaly / Risk)           │
     │                     ▼
     └────────────► [AI Triage Layer (LLM)]
                   (Summary + Remediation)
                           │
                           ▼
                [PostgreSQL Database]

Tech Stack
 * Backend & Web Framework: Python, Django, Django REST Framework (DRF)
 * Asynchronous Processing: Celery, Redis
 * Database: PostgreSQL (SQLite supported for quick local testing)
 * Machine Learning: scikit-learn, pandas, NumPy, joblib
 * AI / LLM Layer: LLM API / structured prompt pipeline with fallback handling
 * Cyber Security Focus: Log analysis, brute-force & anomaly detection, RBAC, OWASP-conscious Django configuration
 * Containerization: Docker, Docker Compose
Project Structure
ai-soc-threat-dashboard/
├── config/                  # Django settings, URLs, WSGI/ASGI, Celery config
├── logs_app/                # Log ingestion, parsers, models, views, serializers
├── threat_engine/           # Rule checks, ML inference service, AI triage service
├── ml_pipeline/             # Data prep, feature engineering, training scripts, saved models
├── templates/               # Dashboard & alert triage templates (if using Django templates)
├── tests/                   # Unit & integration tests
├── docker-compose.yml       # Multi-service setup (web, worker, redis, db)
├── Dockerfile
├── requirements.txt
├── .env.example
└── README.md

Local Setup & Installation
1. Clone the Repository
git clone [https://github.com/](https://github.com/)<your-username>/ai-soc-threat-dashboard.git
cd ai-soc-threat-dashboard

2. Create and Activate Virtual Environment
python -m venv venv
# On Linux/macOS:
source venv/bin/activate
# On Windows:
venv\Scripts\activate

3. Install Dependencies
pip install -r requirements.txt

4. Configure Environment Variables
Copy .env.example to .env and set your secrets and keys:
cp .env.example .env

Example .env variables:
DEBUG=True
SECRET_KEY=replace-with-a-strong-secret-key
ALLOWED_HOSTS=127.0.0.1,localhost
DATABASE_URL=postgres://soc_user:soc_password@localhost:5432/soc_db
REDIS_URL=redis://localhost:6379/0
LLM_API_KEY=your-llm-api-key

5. Run Migrations & Train/Load ML Model
python manage.py makemigrations
python manage.py migrate
python ml_pipeline/train_model.py
python manage.py createsuperuser

6. Start the Application
python manage.py runserver

In separate terminals (when using Celery):
celery -A config worker -l info

Running with Docker Compose
docker compose up --build

Security & Design Considerations
 * Alert Prioritization Over Raw Noise: Instead of treating every unusual log as a confirmed breach, the system combines heuristic checks with ML risk scoring so analysts focus on high-severity events first.
 * Controlled AI Usage: AI summaries and remediation suggestions are triggered on filtered/elevated alerts rather than every single raw log line, keeping latency and API usage predictable.
 * Safe Log Handling: Uploaded log files and API payloads are size-checked, parsed safely, and validated before database storage or model scoring.
 * Analyst Oversight: Automated scores and AI recommendations assist triage; analysts can confirm, escalate, or dismiss incidents with audit history.
Roadmap / Future Improvements
 * Real-time log streaming connectors (Syslog / Filebeat / webhook ingestion)
 * IP enrichment (GeoIP, ASN, threat feed lookup with caching)
 * Automated response playbooks (exporting firewall/WAF rules or temporary blocklists)
 * Model drift monitoring and periodic retraining pipeline
 * Role-based alert assignment and SLA tracking
Interview Highlights
 * Why combine ML + Rules + AI? Rules catch known patterns fast, ML spots statistical anomalies in traffic/auth behavior, and AI translates technical signals into clear triage context and remediation steps.
 * False Positive Management: Risk thresholds, feature engineering, and analyst feedback help separate benign traffic bursts from genuine attacks.
 * Production Readiness: Decoupling heavy analysis via background workers, keeping secrets in environment variables, and enforcing access controls.
License
This project is licensed under the MIT License. See the LICENSE file for details.

---



