# Story Bank — Master STAR+R Stories

This file accumulates your best interview stories over time. Each evaluation (Block F) adds new stories here. Instead of memorizing 100 answers, maintain 5-10 deep stories that you can bend to answer almost any behavioral question.

## How it works

1. Every time `/career-ops oferta` generates Block F (Interview Plan), new STAR+R stories get appended here
2. Before your next interview, review this file — your stories are already organized by theme
3. The "Big Three" questions can be answered with stories from this bank:
   - "Tell me about yourself" → combine 2-3 stories into a narrative
   - "Tell me about your most impactful project" → pick your highest-impact story
   - "Tell me about a conflict you resolved" → find a story with a Reflection

## Stories

### [Database Performance] Dynamic Query Framework
**Source:** Report #006 — CERN — Backend Software Engineer
**S (Situation):** Practo clinical APIs were CPU-heavy on large hospital databases (GBs to TBs)
**T (Task):** Build shared query optimization layer for data-heavy clinical APIs
**A (Action):** Designed dynamic query framework adopted across modules on monolithic deployment
**R (Result):** 40% CPU reduction across clinical APIs
**Reflection:** Would have added query plan caching earlier — database optimization compounds across the system
**Best for questions about:** performance optimization, database design, shared infrastructure, technical ownership

### [Data Modeling] HL7 Patient Data Exchange
**Source:** Report #006 — CERN — Backend Software Engineer
**S (Situation):** Practo expanding to KSA/UAE markets requiring certified HIMS compliance
**T (Task):** Design async data exchange layer handling multiple HL7 message event types
**A (Action):** Built async HL7 layer using cron jobs + priority queue for different message types
**R (Result):** Enabled market expansion with certified compliance
**Reflection:** Domain-specific data standards require deep collaboration with domain experts — pure engineering isn't enough
**Best for questions about:** data modeling, regulatory compliance, system design, cross-domain integration

### [Infrastructure] EU Sovereign Cloud Buildout
**Source:** Report #006 — CERN — Backend Software Engineer
**S (Situation):** Microsoft RepMAP needed infrastructure in new EU sovereign cloud regions
**T (Task):** Scope and deliver cross-team infrastructure buildout
**A (Action):** Led scoping, coordinated across engineering/TPM/EM teams, mentored 2 vendors on execution
**R (Result):** Compressed deployment timelines from months to weeks
**Reflection:** Documented the buildout process so it could be repeated — the real win was making it reproducible
**Best for questions about:** leadership, cross-team collaboration, infrastructure, mentoring

### [Startup / Founding] Hephestos Full Backend
**Source:** Report #007 — Tracebit — Founding Engineer
**S (Situation):** Co-founded a Shopify email marketing automation suite; 2-person team, sole engineer
**T (Task):** Design and build the complete backend from scratch
**A (Action):** Built async event-driven architecture: Shopify webhooks → Google Pub/Sub → job orchestrator → custom workflows
**R (Result):** Working product with full automation pipeline
**Reflection:** Failed to find PMF — learned that building fast matters but building the right thing matters more
**Best for questions about:** startup experience, founding engineer, ownership, building from scratch, handling ambiguity

### [Code Quality] Automated Test Framework
**Source:** Report #007 — Tracebit — Founding Engineer
**S (Situation):** Amadeus release deployments were slow and error-prone
**T (Task):** Build automated test framework to speed up release cycle
**A (Action):** Introduced comprehensive automated testing framework
**R (Result):** 70% reduction in deployment turnaround time
**Reflection:** Investing in test infrastructure early pays compound returns — every future release is faster
**Best for questions about:** code quality, testing, CI/CD, process improvement

### [Multi-Tenant] Azure Entra 10M+ Tenants
**Source:** Report #008 — Tines — Senior Software Engineer (Backend)
**S (Situation):** Security Defaults needed rollout across 10M+ Azure tenants without degrading individual tenant experience
**T (Task):** Ensure fair resource allocation at massive multi-tenant scale
**A (Action):** Designed rollout with tenant security telemetry, monitoring per-tenant impact
**R (Result):** MFA enabled for admin users across 10M+ tenants; 10% conversion uplift
**Reflection:** Multi-tenant fairness is about instrumentation first — you can't balance what you can't measure
**Best for questions about:** scale, multi-tenant systems, fairness, resource allocation, rollouts

### [Reliability] Auth API Error Resolution
**Source:** Report #008 — Tines — Senior Software Engineer (Backend)
**S (Situation):** Recurring 5xx errors across 3 high-traffic authentication APIs at Microsoft
**T (Task):** Diagnose root causes and implement targeted fixes
**A (Action):** Analyzed error patterns across services, implemented targeted fixes for each API
**R (Result):** Reduced Sev 2 on-call noise for the team
**Reflection:** Pattern recognition across multiple services reveals systemic issues that per-service debugging misses
**Best for questions about:** reliability, debugging, on-call, incident response, systematic problem-solving

### [Monitoring] MFA Challenge API Monitoring
**Source:** Report #006 — CERN — Backend Software Engineer
**S (Situation):** Sign-up friction went undetected for 1-2 weeks in RepMAP's MFA flow
**T (Task):** Build monitoring for proactive detection of degraded UX across millions of sessions
**A (Action):** Built Azure Data Explorer dashboards monitoring friction in sign-up flow and session risk scoring
**R (Result):** Reduced detection time from 1-2 weeks to near real-time; drove 3P vendor recalibration
**Reflection:** Cross-org collaboration (3P vendors) is slower but the only path — you can't fix what you can't see
**Best for questions about:** observability, stakeholder management, data-driven decisions, operational excellence
