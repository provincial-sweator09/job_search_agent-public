# Autonomous Job Search Agent

An autonomous, self-correcting AI agent that discovers job listings, scores them against a candidate profile, and drafts tailored application packages for senior go-to-market operations roles. It runs on a schedule, filters listings with deterministic scoring, drafts application materials with an LLM, verifies every claim against the candidate's resume, and learns from outcomes through a governed semantic memory.

> The source code is private. This README describes the design.

---

## Key features

* **Multi-source discovery:** collects listings from a job search API and from public applicant tracking system (ATS) endpoints, then normalizes and deduplicates them across sources.
* **Deterministic fit scoring:** scores each listing with vector retrieval and SQL against a weighted rubric stored in the database, not with an LLM prompt. Hard gates (compensation, location and workplace, contract roles) are enforced in SQL.
* **Evidence-based fit judgments:** rates several fit dimensions from cited passages of the listing. Dimensions without enough evidence stay unscored and go to human review instead of being guessed.
* **Verified application drafting:** an LLM drafts pitch bullets and a cover letter as structured output. Every claim must cite a resume source and quote it exactly. A deterministic critic checks sources, quotes and metrics, and three failed attempts stop the listing at human review.
* **Bounded self-correction:** fragile steps (generation, parsing) run inside a retry loop that feeds earlier validation errors back into the next attempt, with a fixed retry and token budget.
* **Governed semantic memory:** verified lessons are ranked by similarity, utility weight and recency decay. A daily sweep removes stale or repeatedly rejected lessons while protecting resume evidence that past applications cite.
* **Checkpointed pipeline state:** each listing moves forward through `DISCOVERED → SCORED → DRAFTED → VERIFIED → READY`, so a restarted worker resumes without repeating model calls.
* **Human approval and guardrails:** autonomy is off by default and can only be enabled after an offline benchmark passes. Mid-range scores wait in an approval queue. Daily caps limit package generation and outbound notices, and failures go to a dead-letter table with alerts.
* **Untrusted-input handling:** listing text is stripped of hidden markup, normalized, escaped and wrapped in explicit delimiters before it reaches a model.
* **Observability without content capture:** model-call telemetry records model, request hash, token counts, latency and outcome, never prompt bodies or hidden reasoning.
* **Notifications:** high-match alerts by chat webhook and email, plus a weekly pipeline digest.

---

## Tech stack

* **Language:** Python 3.10+
* **LLM:** OpenAI API (structured outputs with Pydantic for drafting, embeddings for retrieval)
* **Database:** libSQL / Turso, with vector search; local SQLite for tests
* **Notifications:** Resend email and Discord webhooks
* **Automation:** GitHub Actions for scheduled runs, CI and evaluation workflows, with a Cloudflare Worker that triggers the scheduled run on time

---

## Architecture

| Module | Responsibility |
| --- | --- |
| `job_agent.py` | CLI and workflow orchestration |
| `job_sources.py` | Source adapters, filtering and listing aggregation |
| `job_evaluation.py` | Model schemas, validation, scoring and package generation |
| `fit_judgment.py` | Deterministic fit dimensions, eligibility and evidence routing |
| `holistic_fit_grading.py` | Experimental LLM fit grader with code-verified quotes, run as an audit-only shadow |
| `scoring_repository.py` | Rubric storage, vector evidence retrieval and SQL scoring |
| `workflow_governance.py` | Model and prompt routes, token budgets, checkpoints and telemetry |
| `production_guardrails.py` | Approvals, daily action caps, dead letters and alerts |
| `listing_security.py` | Hidden-markup removal and untrusted-data wrapping |
| `memory_service.py`, `memory_repository.py` | Retry handling and semantic-memory lifecycle |
| `notifications.py` | Email, webhook and digest delivery |
| `database.py` | Connection selection and additive schema lifecycle |

### Design principles

* **Models draft, code decides.** Scores, eligibility, routing and arithmetic are deterministic. Models extract or draft, and code verifies what they return.
* **Additive schema changes.** Migrations never delete or merge existing records. If a constraint cannot be added safely, the data is kept and the condition is reported.
* **Shadow before switch.** New scorers run alongside the production scorer and record only comparisons until a blind, human-rated benchmark supports switching.
* **Fail closed.** Partial configuration, missing evidence and failed verification stop the step rather than fall back silently.

---

## Main workflow

1. Initialize the database schema and working memory.
2. Collect and deduplicate listings from all sources.
3. Skip listings already seen.
4. Score each listing with deterministic evidence and rubric rules.
5. Store qualifying listings.
6. For top matches, draft, verify and checkpoint an application package, then send alerts.
7. Clean up expired failure records and run the memory sweep.

---

## Evaluation and testing

* **Golden regression:** a weekly workflow compares the scorer with blind human ratings of sampled listings and reports aggregate metrics only.
* **Shadow benchmark:** an offline run over a labeled dataset reports score error and decision accuracy without generating packages or sending notifications.
* **Regression suite:** about 40 isolated test modules cover deduplication, migrations, scoring, critic verification, memory governance, guardrails, notification failures and the scheduling worker. Tests use temporary local databases and mocked providers; live-service checks are opt-in.
