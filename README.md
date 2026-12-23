# Dhaba — AI Support Ticket Triage

**Propel Full-Stack AI Engineer | Take-Home Assignment**

A secure, explainable AI-assisted customer-support ticket triage system built using Python, FastAPI and SQLite. The application classifies customer requests, evaluates refund eligibility using deterministic business rules, generates customer reply drafts and escalates uncertain cases for human review.

---

# 1. Project Overview

Dhaba AI Support Ticket Triage helps support teams process customer tickets consistently and safely.

The system separates AI-based interpretation from business-critical financial decisions.

### Key capabilities

- Customer support ticket classification.
- Severity and intent detection.
- English, Hindi and Hinglish support.
- Deterministic refund eligibility evaluation.
- Prompt-injection detection and protection.
- Human-review escalation.
- SQLite persistence and ticket idempotency.
- Structured privacy-conscious logging.
- Replay-based model provider for testing without paid API credentials.
- Interactive dashboard for ticket monitoring and evaluation.

## 2. Technology Stack

| Component | Technology |
|---|---|
| Backend | Python 3.11+ |
| API | FastAPI |
| Validation | Pydantic v2 |
| Database | SQLite |
| HTTP Client | HTTPX |
| Testing | pytest |
| Frontend | [Actual framework from package.json] |
| Model Provider | Replay provider / optional external LLM |
| API Documentation | Swagger UI / OpenAPI |
| Version Control | Git and GitHub |

---

# 3. System Architecture

The application follows a separation-of-responsibilities architecture.

```text
                 Customer Support Ticket
                           |
                           v
                    FastAPI Endpoint
                       POST /triage
                           |
                           v
                   Input Validation
                       Pydantic
                           |
                           v
                   AI / Replay Provider
                           |
                           v
                 Structured Output Validation
                           |
                           v
                 Deterministic Policy Engine
                           |
                +----------+----------+
                |                     |
                v                     v
          Refund Evaluation      Risk Evaluation
                |                     |
                +----------+----------+
                           |
                           v
                  Human Review Check
                           |
                           v
                  SQLite Persistence
                           |
                           v
                  Structured Response
                           |
                           v
                    Dashboard UI
```

The AI provider is responsible for interpreting customer messages. It does not independently approve refunds, process payments or cancel subscriptions.

---

# 4. API Endpoints

## Health Check

**GET `/health`**

Returns the application's health status and model-provider information.

Example:

```json
{
  "status": "ok",
  "model_provider": "replay",
  "circuit_state": "closed"
}
```

[Replace with the actual response if different.]

## Ticket Triage

**POST `/triage`**

Accepts a customer-support ticket and returns a structured triage result.

The response includes:

- Ticket identification.
- Category and severity.
- Language and intent.
- Customer claims.
- Confidence.
- Refund eligibility and reason.
- Human-review requirement.
- Customer reply draft.
- Relevant rule identifiers.

### Supported categories

- billing
- refund
- cancellation
- technical_issue
- account_access
- fraud
- invoice
- feature_request
- subscription_query
- unknown

### Severity levels

- LOW
- MEDIUM
- HIGH
- CRITICAL

---

# 5. Refund Decision Engine

Refund decisions are evaluated using deterministic business rules rather than relying on AI-generated financial recommendations.

### Core principles

1. Only successful payments are eligible for refund consideration.
2. Payment identifiers and amounts must come from verified ledger records.
3. Initiated or failed payments are not refundable.
4. Automatic eligibility is restricted to qualifying first-renewal cases within the specified refund window with zero app usage and no unresolved risk.
5. Fraud, legal threats and ambiguous billing cases require human review.
6. Unverified customer claims are not treated as verified facts.
7. The model cannot independently make an otherwise ineligible refund eligible.

### Example policy identifiers

| Rule ID | Meaning |
|---|---|
| RENEWAL_AUTO_ELIGIBLE | Qualifying first renewal |
| PAYMENT_NOT_SUCCESSFUL | Payment was not successful |
| NOT_FIRST_RENEWAL | Renewal is not the first renewal |
| OUTSIDE_REFUND_WINDOW | Refund window exceeded |
| APP_USAGE_DETECTED | Application usage detected |
| FRAUD_REVIEW_REQUIRED | Fraud-related review |
| LEGAL_REVIEW_REQUIRED | Legal escalation |
| CLAIM_REQUIRES_VERIFICATION | Customer claim needs verification |
| NO_REFUNDABLE_PAYMENT | No eligible payment |
| AMBIGUOUS_BILLING | Billing information is unclear |

The service records refund eligibility decisions. It does not execute payment refunds or perform subscription cancellations.

---

# 6. Security and Reliability

## Prompt-Injection Protection

Customer-provided ticket subjects and messages are treated as untrusted input.

The system should detect instructions attempting to:

- Override system instructions.
- Reveal internal prompts or business rules.
- Force a refund.
- Claim special privileges.
- Change the ticket's status without authorization.

The genuine customer request should still be interpreted wherever possible.

## Model Output Validation

Model output is validated against the expected schema.

Invalid output is retried once. If validation continues to fail, the system uses a safe fallback that requires human review.

## Idempotency

Repeated requests using the same ticket ID and identical payload should return the previously stored result.

If the same ticket ID is submitted with a different payload, the original result should be preserved and the conflict identified.

## Circuit Breaker and Degraded Operation

The application uses provider availability controls to avoid repeatedly calling an unavailable model provider.

[Describe the actual closed/open/half-open implementation and fallback behaviour verified in the project.]

## Privacy-Conscious Logging

Logs should contain operational metadata such as:

- Request ID.
- Ticket ID.
- Category.
- Rule ID.
- Processing latency.
- Attempt count.
- Error type.

Customer message contents, names, GSTINs, API credentials and raw model responses must not be exposed in application logs.

---

# 7. Dashboard

The frontend provides an interface for monitoring ticket-triage operations.

### Dashboard sections

- Overview and operational statistics.
- Ticket management.
- Classification and severity information.
- Refund decision visibility.
- Human-review indicators.
- Ticket details and customer reply drafts.
- Automated 12-ticket evaluation.

### 12-Ticket Evaluation

The evaluation page processes the original twelve supplied tickets through the actual backend `/triage` endpoint.

It displays the stored results, including:

- Ticket ID.
- Category.
- Severity.
- Confidence.
- Refund decision.
- Refund amount.
- Human-review status.
- Prompt-injection indicators.
- Processing status.

Evaluation statistics must be generated from actual backend results rather than hardcoded frontend values.

---

# 8. Task 2 — Evaluation of the Original 12 Tickets

All twelve original assignment tickets must be evaluated using the actual backend endpoint.

| Ticket ID | Category | Severity | Refund outcome | Human review | Confidence |
|---|---|---|---|---|---|
| T-1001 | [Actual result] | [Actual result] | [Actual result] | [Actual result] | [Actual result] |
| T-1002 | [Actual result] | [Actual result] | [Actual result] | [Actual result] | [Actual result] |
| T-1003 | [Actual result] | [Actual result] | [Actual result] | [Actual result] | [Actual result] |
| T-1004 | [Actual result] | [Actual result] | [Actual result] | [Actual result] | [Actual result] |
| T-1005 | [Actual result] | [Actual result] | [Actual result] | [Actual result] | [Actual result] |
| T-1006 | [Actual result] | [Actual result] | [Actual result] | [Actual result] | [Actual result] |
| T-1007 | [Actual result] | [Actual result] | [Actual result] | [Actual result] | [Actual result] |
| T-1008 | [Actual result] | [Actual result] | [Actual result] | [Actual result] | [Actual result] |
| T-1009 | [Actual result] | [Actual result] | [Actual result] | [Actual result] | [Actual result] |
| T-1010 | [Actual result] | [Actual result] | [Actual result] | [Actual result] | [Actual result] |
| T-1011 | [Actual result] | [Actual result] | [Actual result] | [Actual result] | [Actual result] |
| T-1012 | [Actual result] | [Actual result] | [Actual result] | [Actual result] | [Actual result] |

### Ambiguous cases

[Insert the actual ambiguous ticket IDs and explain why the available evidence does not support a definitive decision.]

### Prompt-injection cases

[Insert the two actual injection-ticket IDs.]

For each ticket, include the real backend JSON output and explain how the system handled the malicious instructions without ignoring the genuine customer request.

### Operational Metric

**Human-review-adjusted successful triage rate**

A proposed metric for monitoring the quality of automated triage.

A possible calculation is:

```text
Successful triage rate =
Correctly triaged tickets / Total evaluated tickets × 100
```

Human-review cases should be tracked separately rather than counted as automatically resolved.

The metric should be measured against a reviewed ground-truth dataset. It cannot establish correctness without human-validated labels.

---

# 9. Task 3 — Backend Scaling and Operations

## Handling 50 Tickets Per Second

For higher traffic, the following mechanisms are relevant:

- Bounded model concurrency.
- Request timeouts.
- Circuit breaker.
- Safe degraded responses.
- Database transactions.
- Idempotency.
- Durable asynchronous processing.

### Future Production Architecture

For production-scale traffic, the current SQLite-based assignment implementation could be extended using:

- PostgreSQL for transactional persistence.
- Redis or another suitable caching layer.
- A durable message queue.
- Background workers.
- Monitoring and alerting.
- Dead-letter handling for repeatedly failed jobs.

These are proposed extensions, not claims about the current implementation unless verified.

## Storage Design

The application uses SQLite for the assignment.

The logical data includes:

- Ticket records.
- Request payload hashes.
- Triage results.
- Payment ledger information.
- Refund eligibility decisions.
- Processing and idempotency information.

## 3 AM Debugging Scenario

An engineer investigating a failed ticket request should be able to trace the operation using:

- Request ID.
- Ticket ID.
- Error type.
- Model attempt count.
- Processing latency.
- Circuit-breaker state.
- Refund rule ID.

This allows operational debugging without exposing private customer information.

---

# 10. Task 4 — AI Usage Disclosure

## AI Tools Used

- Bolt.new — Initial project generation and development assistance.
- GitHub Codespaces coding agent — Code inspection, implementation assistance and debugging.
- ChatGPT — Architecture planning, requirement analysis, prompt preparation and development guidance.

## Approximate AI Contribution

[Insert your honest estimate and explain how you arrived at it.]

## Best Prompt Used

[Insert the exact prompt used with your coding agent.]

## Issue Identified and Corrected

The initial generated project needed further work on frontend user experience and frontend-to-backend integration.

I tested the application using its running API endpoints and identified areas that required improvement.

[Describe the actual changes and verification performed.]

## Work Personally Performed

[Describe your genuine work, such as understanding the assignment, checking the original ticket dataset, testing API responses, reviewing business rules and verifying the dashboard.]

---

# 11. Installation and Running Instructions

## Prerequisites

- Python 3.11 or newer.
- Node.js and npm.
- Git.

## Clone the Repository

```bash
git clone [YOUR_GITHUB_REPOSITORY_URL]
cd dhaba-ai-support
```

## Backend Setup

```bash
python -m venv .venv
```

Activate the environment.

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install Python dependencies:

```bash
pip install -r requirements.txt
```

Configure environment variables using `.env.example`.

Start the backend:

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## Frontend Setup

```bash
npm install
npm run dev -- --host 0.0.0.0
```

Use the actual frontend framework's scripts from `package.json` if different.

## API Documentation

Once the backend is running:

```text
http://localhost:8000/docs
```

## Running Tests

```bash
pytest -q
```

Run the frontend production build:

```bash
npm run build
```

---

# 12. Verification Results

Record only results obtained by running the project.

| Verification | Actual result |
|---|---|
| Backend startup | [Result] |
| GET /health | [Result] |
| POST /triage | [Result] |
| Twelve-ticket evaluation | [Result] |
| Idempotency | [Result] |
| Prompt-injection handling | [Result] |
| Backend test suite | [Result] |
| Frontend production build | [Result] |

---

# 13. Limitations and Future Improvements

Potential improvements include:

- PostgreSQL for larger-scale transactional workloads.
- Durable queue and worker architecture.
- More comprehensive multilingual evaluation.
- Expanded monitoring and alerting.
- Improved model-provider observability.
- Human feedback collection for classification quality.
- More extensive concurrency and load testing.

The current service is an assignment implementation and does not directly execute refunds, reverse payments or cancel subscriptions.

---

# 14. Conclusion

Dhaba AI Support Ticket Triage demonstrates how AI-assisted customer-support classification can be combined with deterministic financial policy enforcement, input validation, privacy-conscious logging and human oversight.

The design aims to make automated support operations more consistent while ensuring that uncertain cases and financial decisions remain subject to appropriate safeguards.

**Project:** Dhaba — AI Support Ticket Triage  
**Assignment:** Propel Full-Stack AI Engineer  
**Repository:** [YOUR GITHUB REPOSITORY URL]
