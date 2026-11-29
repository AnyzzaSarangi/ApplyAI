# ApplyAI 🎯

**Your agent fills the form. You press submit.**

ApplyAI is an open-source, human-in-the-loop AI agent that discovers job openings, matches them to your resume, and pre-fills application forms. It then tracks company responses in your inbox and keeps you updated. It never submits an application or replies to a recruiter without you.

> 🚧 **Status: early development.** The architecture below is the plan, and features are being built in the open. Stars, issues, and contributions are welcome.

## What ApplyAI will do

- 🔎 **Discover** openings from companies you add (Greenhouse, Lever, Ashby and similar public job-board APIs)
- 🧠 **Match** jobs to your resume using embeddings plus LLM re-ranking, with the reasoning shown
- ✍️ **Pre-fill** application forms from your verified profile using browser automation (Playwright)
- ⏸️ **Pause for your approval**: you see a screenshot and all field values before anything is submitted
- 📬 **Track responses** through read-only Gmail access and email you status updates
- 📊 **Estimate outcomes** (likely interview, rejection, or ghosted) from response timing and email wording, using a transparent, explainable score

## What ApplyAI will never do

- ❌ Submit an application without your explicit approval
- ❌ Reply to recruiters or companies on your behalf (Gmail access is **read-only**)
- ❌ Answer free-text questions ("Why do you want to work here?") for you. They are flagged for you to answer.
- ❌ Bypass CAPTCHAs or log-in walls
- ❌ Scrape platforms that forbid automation in their terms of service

## Architecture

```
React Dashboard
      │
API Gateway (Spring Cloud Gateway: JWT validation, routing)
      │
 ┌────┴──────────┬───────────────┬────────────────────┐
 auth-service    profile-service  job-service          application-service
 (Spring Boot)   (FastAPI)        (Spring Boot)        (FastAPI + LangGraph
                                                        + Playwright)
      └───────────────┴──── RabbitMQ (events) ──┴───────────┐
                                                             │
                             mail-tracker-service     notification-service
                             (Gmail read-only,        (updates to you only)
                              classifier, outcomes)
```

| Service | Stack | Responsibility |
|---|---|---|
| `api-gateway` | Spring Cloud Gateway | Routing, JWT check, rate limiting |
| `auth-service` | Spring Boot, Spring Security | Users, login, tokens |
| `profile-service` | Python, FastAPI | Resume parsing, verified profile, embeddings |
| `job-service` | Spring Boot | Company registry, job fetching, matching |
| `application-service` | Python, LangGraph, Playwright | Form filling, approval gate, audit log |
| `mail-tracker-service` | Python | Read-only Gmail, email classification, outcome estimate |
| `notification-service` | Spring Boot | Status emails to the user |

Each service owns its own database. Services communicate over REST and RabbitMQ events. Shared API and event schemas live in [`/contracts`](./contracts).

## Tech stack

**Backend:** Java, Spring Boot, Spring Security (JWT), Spring Cloud Gateway
**Agent:** Python, FastAPI, LangGraph, Playwright
**AI:** pluggable LLM provider (Groq, Anthropic, or local Ollama), sentence-transformers
**Data:** PostgreSQL + pgvector, Redis, RabbitMQ
**Frontend:** React
**DevOps:** Docker, Docker Compose, GitHub Actions, Swagger/OpenAPI, Prometheus + Grafana

## Getting started

Setup instructions will land with the first runnable milestone. In the meantime:

```bash
git clone https://github.com/AnyzzaSarangi/ApplyAI.git
cd ApplyAI
cp .env.example .env   # then fill in your own values
```

## Roadmap

- [ ] Monorepo skeleton and Docker Compose
- [ ] `auth-service` and `api-gateway`
- [ ] Resume parsing and verified profile
- [ ] Job discovery from Greenhouse / Lever / Ashby
- [ ] Matching and ranking
- [ ] Form pre-fill with the human approval gate
- [ ] Gmail tracking and status digests
- [ ] Outcome estimation
- [ ] React dashboard
- [ ] One-command self-hosting and public docs

## Contributing

Contributions are welcome. A `CONTRIBUTING.md` and `good first issue` labels are coming soon. Ideas for new job-source adapters are especially welcome.

## Responsible use

ApplyAI is a productivity assistant, not a mass-application bot. Respect each site's terms of service, review everything before approving, and keep your applications honest.

## License

Apache License 2.0. See [LICENSE](./LICENSE).