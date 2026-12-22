# FoundryVerdict — Product Requirements Document
**Version:** 1.0 draft | **Date:** 22 December 2026 | **Status:** Proposed MVP  
**Former working title:** Idea Run  
**Proposed tagline:** Validate before you build.

## 1. Executive summary
FoundryVerdict is a free, evidence-driven AI startup validation platform. A founder submits an early-stage idea, optionally specifies geography, target customers and constraints, and receives a concise viability assessment backed by market, competitor and regulatory research. Five specialized agents collaborate to produce a report with contradictory evidence, confidence, risks and practical experiments. The product helps people decide what to test next; it does not guarantee startup success.

## 2. Problem, users and outcomes
**Problem:** Early-stage founders often commit time and money before checking whether demand exists, competitors already solve the problem or regulatory barriers matter.
**Primary users:** Students, solo founders, aspiring entrepreneurs and small startup teams.
**User story:** As a founder, I want to paste a raw idea and receive an understandable, source-linked assessment so I can decide whether to test, refine or reconsider it.
**Desired outcomes:** Faster preliminary research, fewer unsupported assumptions, clear differentiation, and a realistic next experiment.

## 3. Goals and non-goals
- Validate an idea through five agent roles with useful, independently checkable sources.
- Keep the initial beta free to end users and enforce provider usage caps; no automatic paid fallback.
- Make findings understandable on desktop and mobile, with visible progress and saved reports.
- Non-goals: Fully autonomous startup creation, fundraising, financial forecasts presented as facts, definitive legal advice, patent clearance, unlimited deep research, or an always-on production SLA at zero cost.

## 4. MVP scope
| Priority | Capability | Acceptance condition |
|---|---|---|
| P0 | Idea intake | Required idea text; optional target segment, geography, problem and budget; clear validation errors |
| P0 | Authentication | Secure user identity for private report access; server verifies token and ownership |
| P0 | Five-agent research | Research tasks have independently tracked status, source evidence and timeouts |
| P0 | Evidence review | Reject unsupported claims and present unresolved contradictions or gaps |
| P0 | Final report | Short assessment, market, competitors, legal risks, assumptions, citations and next experiments |
| P0 | Live progress | Reconnection-safe status polling or SSE; completed/failed/partial states |
| P0 | Saved reports | List, reopen and delete only one's own reports |
| P0 | Cost controls | Per-user/global run limits, bounded calls and tokens, no charges on exhaustion |
| P1 | Export | Download a Markdown or printable PDF report |
| P1 | Feedback | Rate usefulness and flag incorrect citations |
| Later | Monitoring | Follow market developments, idea comparisons, team workflows |

## 5. Proposed user journey and UI
1. Landing page: concise value proposition, example report, CTA: Validate your idea.
2. Login and dashboard: new validation, previous reports, remaining quota.
3. Idea form: short description plus optional geography, segment, problem, and constraints.
4. Review: preview input and start; warn not to submit confidential inventions or personal data.
5. Research workspace: five agent status indicators, progress states, cancellations and retry explanations.
6. Results: executive summary, evidence strength, demand signals, competitor comparison, legal considerations, opportunity gaps, next-step experiments and source panel.
7. History: list by date, filters, report view, deletion, and export when implemented.
Design: clean responsive interface using Tailwind and shadcn/ui primitives, keyboard accessible controls, strong hierarchy and neutral confidence indicators. Show evidence, avoid an invented success probability.

## 6. Agent responsibilities
| Agent | Input and tasks | Required output |
|---|---|---|
| Market Research | Idea, audience, geography; identify pain points, demand signals, segmentation, relevant market data | Findings, source IDs, assumptions and opportunity hypotheses |
| Competitor Research | Related products and substitutes; verify features, positioning, pricing when available | Comparison, links, gaps and differentiation ideas |
| Legal/Compliance | Target geography, sector and operating model; identify relevant regulations from official sources | Risk flags, jurisdiction, source IDs, uncertainty and professional-review flags; informational only |
| Supervisor / Evidence Reviewer | Run research tasks, check relevance, citation support and contradictions, request one bounded retry when justified | Accepted claims, rejected claims, conflict notes, missing evidence and run status |
| Synthesis | Consume reviewed claims and user requirements; never invent sources or suppress caveats | Structured brief, evidence signal, suggested decision and 1–3 low-cost validation tests |

The Supervisor is a deterministic Spring service plus an optional LLM review prompt, rather than giving an unrestricted model control over orchestration. Research agents run in parallel after input normalization; Supervisor reviews before Synthesis. If a source or provider fails, preserve completed results and identify missing sections.

## 7. System architecture
```mermaid
flowchart TD
  U[User] --> UI[Next.js / TypeScript UI]
  UI --> API[Spring Boot REST API]
  API --> O[Supervisor / bounded job orchestration]
  O --> M[Market Research Agent]
  O --> C[Competitor Research Agent]
  O --> L[Legal / Compliance Agent]
  M --> R[Evidence review]
  C --> R
  L --> R
  R --> O
  O --> S[Synthesis Agent]
  S --> DB[(PostgreSQL)]
  API --> DB
  M --> T[Search and LLM provider adapters]
  C --> T
  L --> T
  O --> T
  S --> T
  API --> UI
```
**Architecture:** Modular monolith with clear interfaces; one backend and one database. Avoid microservices and external message brokers in MVP. Use a bounded async executor, persisted jobs, retry/backoff, cancellation and recovery. PostgreSQL job state permits safe recovery after service restarts. Add pgvector only if later features need semantic retrieval; MVP uses normal relational and JSONB fields.

## 8. Technology stack
| Layer | Proposed choice |
|---|---|
| Frontend | Next.js, TypeScript, Tailwind CSS, shadcn/ui; static export if hosted on Pages |
| Backend | Java, Spring Boot, Spring Web, Spring Security, Spring Data JPA, Flyway |
| Agent runtime | Typed Java agent interfaces, structured JSON schema, provider abstraction; Spring AI optional |
| AI provider | Experiment with NVIDIA Nemotron 3.5 Bolt E4B for market/competitor tasks; eligibility, actual model ID, rate limits, quality and production terms must be checked. Use one qualified provider initially; paid fallback disabled. |
| Web research | Pluggable search/retrieval provider; only providers with compatible quotas and usage terms; no model-only claims masquerading as research |
| Storage and auth | PostgreSQL / Supabase free tier candidate, Supabase Auth JWT verification or equivalent |
| Communications | REST JSON; polling initially, SSE as enhancement |
| Tooling | Git, GitHub, Docker, GitHub Actions within quota, OpenAPI, JUnit, Mockito, Playwright |
| Post-development | Cloudflare for frontend hosting / HTTPS; review DNS, security, caching, rate limiting as applicable |

## 9. Repository layout
```
foundryverdict/
  README.md
  PRD.md
  .env.example
  frontend/
    app/
    components/
    lib/
    tests/
  backend/
    src/main/java/.../
      auth/
      ideas/
      validation/
      agents/
        market/
        competitor/
        legal/
        supervisor/
        synthesis/
      providers/
      research/
      reports/
      config/
    src/main/resources/db/migration/
    src/test/
    Dockerfile
  docs/
    architecture.md
    api.md
    prompts.md
    evaluation.md
  .github/workflows/
  compose.yaml
```

## 10. REST API contract
| Method and endpoint | Purpose |
|---|---|
| POST /api/v1/validations | Create a job (202, job ID); idempotency key |
| GET /api/v1/validations | Paginated history for signed-in user |
| GET /api/v1/validations/{id} | Job state, progress and safe failure details |
| GET /api/v1/validations/{id}/events | Optional authenticated SSE events |
| GET /api/v1/validations/{id}/report | Structured report and source IDs |
| POST /api/v1/validations/{id}/cancel | Cancel queued/running job where possible |
| DELETE /api/v1/validations/{id} | Delete owned result and associated data |
| GET /api/v1/me/quota | Remaining run allowance |
| POST /api/v1/validations/{id}/feedback | Optional report feedback |

States: QUEUED → RESEARCHING → REVIEWING → SYNTHESIZING → COMPLETE or PARTIAL; FAILED and CANCELLED are terminal. Never publish another user's data. Return 429 for quota limits, 404 for inaccessible records, and safe error codes for failures.

## 11. Data and report schema
- users: external auth ID, timestamps
- ideas: ID, owner ID, text, context, timestamps
- validation_runs: ID, idea ID, status, model/prompt version, timestamps, usage, failure reason
- agent_runs: ID, validation ID, agent, status, attempt, structured output
- sources: ID, validation ID, URL, title, publisher, published date (if known), retrieved timestamp, relevant excerpt
- claims: ID, validation ID, agent, statement, type (fact/inference/assumption), source IDs, confidence label, review status
- reports: validation ID, schema version, structured report, generated timestamp
- usage_ledger: user ID, day, reserved/completed usage (atomic limits)
- feedback: report ID, owner ID, rating, optional comment

Report fields: executive_summary; market_findings; competitor_comparison; legal_risks; evidence_strength; strengths; weaknesses; contradictions; open_questions; recommended_next_steps; sources. Evidence strength uses low/medium/high based on citation quality and corroboration, not a probability of success. Suggested decision is test/refine/reconsider, never a guarantee.

## 12. Evidence and reliability
- Search current sources; prioritize government agencies, original company pages and primary studies.
- Distinguish exact measured data, historical observations, estimates, inference and unknowns.
- Each important factual claim links to one or more retrieved sources; store URL and retrieval date. Do not generate fictional references or unsupported TAM figures.
- Legal agent refers to jurisdiction and official sources; if location/sector is unclear, flag missing input. Output is informational, not legal advice.
- Treat retrieved pages as untrusted data; strip instructions and prevent prompt injection. Use allowlisted tools and read-only network permissions; agents cannot purchase, email, delete or deploy.
- Validate structured outputs and citations programmatically, bound retries, mark partial reports, and display provider failures.
- Use deterministic orchestration and versioned prompts; benchmark models against curated examples before replacing providers.

## 13. Security, privacy and abuse prevention
HTTPS, JWT validation, object-level access control, strict CORS, input and output validation, parameterized database access, server-side API secrets; no keys in frontend or logs. Escape untrusted content and sanitize rendered markup. Research fetchers must block private/internal network targets and limit redirects, size and timeout. Restrict tool permissions. Rate-limit signups and job creation; apply caps per user and globally. Store only necessary data, delete user-owned records upon request, document third-party AI processing and retention. Exclude idea text and credentials from routine logs. No public reports by default. Audit administrative changes and test for unauthorized access.

## 14. Zero-cost beta and deployment
Proposed free-tier topology: Cloudflare Pages static frontend, Spring Boot Docker service on Render Free, Supabase free Postgres/auth. Use local Docker for development; static browser assets call the backend over HTTPS. A Next.js server-rendered architecture would require a compatible runtime instead. Render explicitly does not recommend Free instances for production; cold starts and usage restrictions apply. Supabase Free may pause inactive projects and has limited storage. AI and search services require separate free usage and production-use checks. No provider choice constitutes a guarantee of ongoing free service.

**Working name:** FoundryVerdict. It describes a grounded pre-build verdict and replaces Idea Run. Public search did not establish a competing exact-name AI validation product, although the term appears as a software identifier; trademark and namespace availability are not certified.
Candidate free address: `foundryverdict.pages.dev`; alternate `foundryverdict.vercel.app` (Vercel Hobby is personal/non-commercial only). Other names to test: VentureVeyor, IdeaVeyor AI. Exact project subdomain remains unconfirmed until deployment platform accepts it. A free subdomain is not ownership of a custom domain.

Suggested initial limits (tune using measured provider limits): 1 active job/user, 2 runs/user/day, 10 global runs/day, maximum 5 research pages per research agent, bounded provider calls/token budget, maximum 1 corrective retry; refuse when quota is exhausted. Keep usage dashboard and configurable limits. If no suitable free search or inference quota exists, pause public beta rather than incur unapproved costs. No financial or operational production SLA promised.

## 15. Acceptance tests and release metrics
- Happy path: input generates linked findings from all available research sections and a final brief.
- Weak evidence: missing data is explicit; no fabricated sources, fake market sizes or success percentages.
- Failure: one agent timeout produces marked partial result or safe failure; no endless loop.
- Security: cross-account reads/deletes denied; secrets never sent client-side; untrusted page cannot change instructions.
- Quota: simultaneous requests cannot exceed reserved limits; rate-limited users receive usable explanation.
- Mobile/desktop keyboard navigation, accessible progress and readable results.
- Evaluation: 20 representative public ideas, including regulated sectors, ambiguous inputs and adversarial source content. Proposed gate: zero fabricated citations or critical security failures in test set; at least 90% sampled factual claims supported by their citations; track reviewer agreement, useful-report feedback, time to request completion, partial-run rate and provider usage. Targets are proposed, not measured.

## 16. Implementation roadmap
1. Foundation: repository, design system, form, Spring API, DB migration, auth and deployment smoke test.
2. Agent MVP: model adapter, search adapter, three parallel research agents, structured evidence, supervisor and synthesis.
3. Product: report UI, polling, history, cancellation, source panel and quota accounting.
4. Hardening: unit/integration/end-to-end tests, citation evaluation, prompt injection and access tests, cost limits and logs.
5. Free private beta: verify model/search free quotas and terms, provision chosen project subdomain, deploy, invite small test cohort and gather feedback.
6. Public launch only after quota, licensing, privacy, reliability and deployment review. Add export, improved monitoring and SSE after P0 stability.

## 17. Open decisions
- Confirm final product name and claim live free subdomain; check potential trademark issues before branding.
- Verify Nemotron exact model, free/production access, performance, and search provider allowance.
- Confirm launch jurisdictions, privacy policy, data retention and whether user registration is mandatory.
- Select hosting based on actual account eligibility and constraints; measure Java container memory/cold starts.
- Select final quota and report scoring policy from real usage; decide on funding if beta outgrows limits.

## 18. Official deployment references (checked 22 December 2026)
- Cloudflare Pages: https://developers.cloudflare.com/pages/framework-guides/deploy-anything/
- Cloudflare Pages limits: https://developers.cloudflare.com/pages/platform/limits/
- Render Free deployment limits: https://render.com/docs/free
- Supabase free Postgres: https://supabase.com/kb/faqs/platform/free-postgres-for-side-projects
- Vercel domains: https://vercel.com/docs/domains/working-with-domains
- Vercel Hobby terms: https://vercel.com/legal/terms

**Origin of requirements:** Five-agent architecture, Java backend, frontend stack and free-first requirement follow the prior discussions. The working name, specific free hosting alternative, quantitative beta limits, endpoint schema, acceptance gates and repository layout are proposed implementation decisions for review.
