# PhishShield

**A local cybersecurity education project for phishing awareness and explainable email analysis.**

PhishShield brings together fictional email scenarios, instructor-managed training campaigns, participant simulations, SQLite-based activity tracking, and a transparent rule-based email detector. It is designed for classroom demonstrations and authorized learning—not for sending phishing emails or interacting with real recipients.

> **Status:** PhishShield currently runs locally and is not publicly deployed.

## Project overview

### Problem statement

Phishing awareness exercises need realistic teaching examples, a safe way to practice decisions, and feedback that explains why a message may be suspicious.

### Project overview

PhishShield addresses this learning problem with an offline library of fictional, labelled emails and a local web application for running and reviewing exercises.

The application separates campaign activity from email analysis: participant actions are stored in SQLite, while detector results are presented as explainable rule findings and are not saved as campaign events. The sample dataset currently contains 10 fictional emails: 5 labelled phishing and 5 labelled legitimate.

## Key features

- **Fictional phishing email library:** Includes labelled phishing and legitimate examples for instructor review and training. Sample addresses and URLs use reserved example domains.
- **Campaign management:** Instructors can create campaigns, assign library emails, activate, pause, resume, and complete campaigns.
- **Participant simulation:** Participants join a campaign pseudonymously, review assigned emails, classify them, or choose a safe simulated-link action. The exercise provides educational feedback and records completion.
- **SQLite event tracking:** Persists campaign assignments, participant actions, and deduplicated display, click, and report events locally.
- **Instructor dashboard and analytics:** Shows campaign and scenario summaries, participant progress, response and completion metrics, recent activity, an event timeline, and aggregate CSV export.
- **Explainable rule-based email analysis:** Analyzes a library sample or manually entered message and reports triggered rules, a heuristic risk score, verdict, and limitations. It does not use machine learning.

## Technologies used

| Technology | Use |
|---|---|
| Python | Application, campaign services, analytics, and detection engine |
| Flask | Local web application and routes |
| Jinja templates, HTML, CSS, and JavaScript | User interface and browser-native dashboard charts |
| SQLite (`sqlite3`) | Local campaign and participant event storage |
| Python standard library | Email parsing, rule evaluation, CLI, and test support |
| `unittest` | Automated test suite |

The only third-party runtime dependency listed in `requirements.txt` is Flask (`>=3.0,<4.0`).

## System architecture

```mermaid
flowchart TD
    Browser[Local browser] --> Flask[Flask app and routes]
    Flask --> UI[Jinja templates and static assets]
    Flask --> Campaign[Campaign and participant services]
    Campaign --> Dataset[Fictional email JSON dataset]
    Campaign --> Store[SQLite event store]
    Store --> DB[(Local SQLite database)]
    Flask --> Analytics[Instructor analytics]
    Analytics --> DB
    Flask --> Detector[Rule-based email detector]
    Detector --> Parser[Email input parser]
    Parser --> Rules[Detection rules and weighted scorer]
    CLI[Detection CLI] --> Detector
```

The Flask entry point is [app.py](app.py). Routes are registered in [simulation/__init__.py](simulation/__init__.py); campaign data handling, database access, event storage, and analytics are separated into services under `simulation/`. The fictional dataset lives in [research/data/sample_emails.json](research/data/sample_emails.json). The detector is implemented in `detection/` and is also available through the `/detection` page and command-line interface.

## Project workflow

1. An instructor signs in and creates a campaign, assigns fictional email samples, and activates it.
2. A participant joins the local campaign using a pseudonymous browser-session identifier.
3. The participant reviews assigned messages and submits a classification or simulated-link choice.
4. PhishShield records the participant action, displays educational feedback, and tracks exercise completion.
5. The instructor dashboard aggregates campaign, participant, and event data from SQLite.
6. Separately, an instructor can analyze a library sample or manually entered message. Analysis results do not create campaign events.

No email is sent, and simulated actions do not navigate to external destinations.

## Detection rules and scoring

The detector normalizes structured records, raw email text, or local `.eml` files, then runs eight independent rule checks:

| Rule | Default weight |
|---|---:|
| Sender display-name conflict | 15 |
| Reply-To mismatch | 18 |
| URL risk patterns | 24 |
| Urgency or threat language | 14 |
| Sensitive-information request | 22 |
| Link combined with an action/context request | 25 |
| Suspicious attachment filename metadata | 18 |
| Trusted email-authentication failure | 14 |

Each detected rule contributes its configured weight at most once; repeated matching text does not multiply a rule's contribution. The total is capped at 100. Default score bands are:

- **0–24:** Low — Likely Legitimate
- **25–54:** Medium — Suspicious
- **55–100:** High — Likely Phishing

The score is a configurable heuristic, **not a probability or a measure of real-world accuracy**. The evaluator treats both “Suspicious” and “Likely Phishing” as the positive phishing class. Rule explanations accompany the score so users can inspect the evidence and its limits.

URL checks look for configured textual patterns, such as selected shorteners, IP-address hosts, mismatches between visible URL text and its destination, embedded user information, punycode, and unusually complex hostnames. Attachment checks inspect filenames only. URLs are not contacted, files are not opened, and authentication results are considered trusted only when explicitly supplied as trusted receiver evidence.

## Database overview

The app initializes a local SQLite database at `instance\phishshield.db` by default. Schema and seed initialization are implemented in [simulation/database.py](simulation/database.py); campaign and participant event operations use [simulation/event_store.py](simulation/event_store.py).

| Table | Purpose |
|---|---|
| `campaigns` | Campaign name, description, status, and timestamps |
| `campaign_email_assignments` | Email samples assigned to campaigns |
| `campaign_pauses` | Pause state for campaigns |
| `email_samples` | Sample labels and display metadata; not the email body |
| `participants` | Pseudonymous participant identifier and creation time |
| `participant_actions` | Join, answer, and completion actions |
| `events` | Deduplicated displayed, clicked, and reported events |

Email bodies and teaching explanations remain in the JSON dataset rather than being copied into SQLite. The database uses foreign-key constraints, parameterized SQL values, and uniqueness constraints to prevent duplicate actions. See [database_design.md](database_design.md) for the schema and additional details.

## Security and privacy

- The development server binds to `127.0.0.1`; it is intended for local use.
- Training samples are fictional, and the application does not send emails or contact URLs.
- Participant routes do not request names, email addresses, passwords, or other credentials. Activity is associated with a randomly generated pseudonymous identifier.
- Participant-facing pages withhold sample labels until the participant responds; instructor pages require instructor authentication.
- State-changing forms use session-bound CSRF protection. Session cookies are configured `HttpOnly` and `SameSite=Lax`; production configuration also sets `Secure`.
- Instructor credentials are configured through environment variables, with a Werkzeug password hash rather than a plaintext password.
- Detection parses message text and metadata locally. It does not execute message content, open attachments, or fetch URLs.

These safeguards do not make the project a production-ready public service. The app is currently local-only and not publicly deployed.

## Installation: Windows PowerShell

Open PowerShell and change to the project directory:

```powershell
cd "C:\path\to\PhishShield"
py -3 --version
```

Create and activate a virtual environment, then install the project dependency:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

If PowerShell prevents environment activation, use the virtual environment's interpreter directly as shown below, or activate it from Command Prompt with `.venv\Scripts\activate.bat`.

Instructor pages require credentials. The following commands configure them for the current PowerShell session only; enter the instructor password at the hidden prompt:

```powershell
$env:PHISHSHIELD_ENV = "development"
$env:PHISHSHIELD_SECRET_KEY = (python -c "import secrets; print(secrets.token_hex(32))")
$env:PHISHSHIELD_INSTRUCTOR_USERNAME = "instructor"
$env:PHISHSHIELD_INSTRUCTOR_PASSWORD_HASH = (python -c "from getpass import getpass; from werkzeug.security import generate_password_hash; print(generate_password_hash(getpass()))")
```

Do not use the password itself as `PHISHSHIELD_INSTRUCTOR_PASSWORD_HASH`. These environment variables are not saved to project files.

## Run the project locally

Start the app from the project root:

```powershell
python app.py
```

If you did not activate the virtual environment, run `.\.venv\Scripts\python.exe app.py` instead. Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in a browser on the same computer. The SQLite database is initialized automatically if needed. Stop the server with `Ctrl+C`.

To select a different local port before starting:

```powershell
$env:PHISHSHIELD_PORT = "5050"
python app.py
```

Optional local detector commands:

```powershell
python -m detection.cli evaluate
python -m detection.cli sample <email-id>
python -m detection.cli eml "C:\path\to\message.eml"
```

## Run automated tests

From the project root, run the standard-library test suite:

```powershell
python -m unittest discover -s tests -v
```

The current suite contains **83 tests**; the verified run completed successfully. Tests cover application routes and workflows, authentication and CSRF, campaign/database behavior, analytics, dataset validation, and email parsing and detection.

## Project screenshots

Screenshots are not included yet; placeholders are provided for a future project walkthrough.

- **Instructor dashboard:** `[Dashboard screenshot placeholder]`
- **Campaign management:** `[Campaign management screenshot placeholder]`
- **Participant exercise and feedback:** `[Participant workflow screenshot placeholder]`
- **Email analysis results:** `[Detection results screenshot placeholder]`

## Limitations and future scope

- The example library is intentionally small (10 fictional samples) and is not representative of the diversity of real email.
- Detection uses fixed, explainable rules and configurable heuristic weights. It can miss suspicious messages or flag benign ones; it does not establish that a message is safe.
- Email authentication evidence may be unavailable or untrusted, and attachment safety is not analyzed.
- SQLite data is stored locally; the app does not provide a hosted multi-user service or publicly deployed instance.
- Dashboard results describe activity recorded in this local training application; they are not evidence of organizational phishing resilience.

Possible future work includes expanding the fictional teaching dataset, evaluating rules against broader independently labelled examples, adding more detector explanations and tests, and preparing screenshots and deployment documentation after a deployment model is deliberately selected.

## GitHub repository

[https://github.com/mehakkansal131/PhishShield](https://github.com/mehakkansal131/PhishShield)
---

## Project Screenshots

### 1. Dashboard
![PhishShield Dashboard](screenshots/dashboard.png)

### 2. Campaign Management
![Campaign Management](screenshots/campaign_management.png)

### 3. Participant Workflow
![Participant Workflow](screenshots/participant_workflow.png)

### 4. Email Analysis
![Email Analysis](screenshots/email_analysis.png)