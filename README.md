# 🚀 AI Agency Operating System (AgencyOS)

> **Package:** `ai-agency-operating-system` · **Repository:** [`Vinod-Nex/AI-Agency-Operating-System`](https://github.com/Vinod-Nex/AI-Agency-Operating-System) · **License:** [MIT](LICENSE)

An enterprise-grade, full-stack **AI Agency Operating System** built with **Next.js 15**, **React 19**, **TypeScript**, **Tailwind CSS**, and **Supabase**. Generate commercial proposals and SOW contracts with e-signature links, build multi-line-item invoices, synthesize Jira sprint stories from meeting notes, manage client CRM directories, and track project milestones in one unified workspace.

---

## ✨ Implemented Platform Modules

- **Landing Page & Quick Access (`app/page.tsx`)** — Marketing showcase, feature/pricing anchors, and instant workspace sign-in.
- **Authentication & SSR Session Protection (`components/AuthModal.tsx`, `app/auth/callback/route.ts`, `middleware.ts`)** — Email/password and Google OAuth 2.0 via Supabase SSR, with automatic local demo fallback when Supabase credentials are not configured.
- **Executive Dashboard (`app/(dashboard)/dashboard/page.tsx`)** — Agency KPI cards, revenue metrics, project progress overview, and quick workflow actions.
- **AI Proposal Generator (`app/(dashboard)/proposals/page.tsx`)** — Interactive proposal/quotation builder powered by `lib/aiService.ts` (OpenAI API with built-in structured commercial fallback) and Word/PDF export (`lib/exportUtils.ts`).
- **SOW & Legal Contracts (`app/(dashboard)/contracts/page.tsx`)** — Statement of Work and legal contract generator with IP ownership, governing law, and e-signature link support.
- **Invoice Generator (`app/(dashboard)/invoices/page.tsx`)** — Multi-line-item invoice builder with automatic subtotal, tax calculation, status updates, and Word/PDF export.
- **Jira Story Generator (`app/(dashboard)/jira/page.tsx`)** — Converts meeting notes into structured Jira user stories, story points, and acceptance criteria.
- **Client CRM Directory (`app/(dashboard)/clients/page.tsx`)** — Client directory with search, status filtering, and linked project details.
- **Project Management (`app/(dashboard)/projects/page.tsx`)** — Project portfolio view with status filtering, budgets, deadlines, and progress tracking.
- **Workspace Settings & BYOK (`app/(dashboard)/settings/page.tsx`)** — Agency profile, AI API key settings, team member role controls, notification preferences, and billing tabs.
- **Global Command Palette & Theme Support (`components/CommandPaletteModal.tsx`, `components/ThemeProvider.tsx`)** — Quick AI command launcher (`Cmd+K`) and Light/Dark mode switching.

---

## 📁 Project & Installation Structure

Everything committed in this repository is organized as follows:

```text
AI-Agency-Operating-System/
├── app/                                  # Next.js 15 App Router pages, layouts & routes
│   ├── (dashboard)/                      # Workspace dashboard layout & feature pages
│   │   ├── layout.tsx                    # Dashboard shell (Sidebar + Header + Command Palette)
│   │   ├── dashboard/page.tsx            # Executive KPIs & workflow overview
│   │   ├── proposals/page.tsx            # AI Proposal & Quotation generator
│   │   ├── contracts/page.tsx            # SOW & legal contract builder
│   │   ├── invoices/page.tsx             # Itemized invoice builder & calculator
│   │   ├── jira/page.tsx                 # AI Jira story & sprint generator
│   │   ├── clients/page.tsx              # Client CRM directory
│   │   ├── projects/page.tsx             # Project tracker & status filters
│   │   └── settings/page.tsx             # Agency profile, team roles & API key settings
│   ├── auth/
│   │   └── callback/route.ts             # Supabase OAuth PKCE callback route
│   ├── globals.css                       # Global Tailwind styles & theme variables
│   ├── layout.tsx                        # Root layout, metadata & ThemeProvider
│   └── page.tsx                          # Public landing page & quick authentication
├── components/                           # Reusable React UI & shell components
│   ├── AuthModal.tsx                     # Email/password & Google OAuth modal
│   ├── CommandPaletteModal.tsx           # Global AI command palette modal
│   ├── Header.tsx                        # Top bar, search trigger & user session menu
│   ├── Sidebar.tsx                       # Workspace sidebar navigation
│   ├── ThemeProvider.tsx                 # Light/Dark theme context provider
│   └── ThemeToggle.tsx                   # Theme switcher control
├── lib/                                  # Core client services & utilities
│   ├── aiService.ts                      # OpenAI synthesis & fallback document generator
│   ├── exportUtils.ts                    # Word (.doc) & printable PDF export helpers
│   └── supabaseClient.ts                 # Supabase client & authentication helpers
├── database/                             # PostgreSQL database migrations
│   └── migration/
│       └── V1__init_schema.sql           # Multi-tenant PostgreSQL schema & indexes
├── testsprite_tests/                     # Automated E2E tests & TestSprite reports
│   ├── TC001_*.py ... TC020_*.py         # Playwright/TestSprite test cases
│   ├── standard_prd.json                 # Standardized PRD for automated testing
│   ├── testsprite_frontend_test_plan.json
│   ├── testsprite-mcp-test-report.md     # Test execution summary
│   └── testsprite-mcp-test-report.html   # Interactive test execution report
├── middleware.ts                         # Supabase SSR session & route protection middleware
├── next.config.mjs                       # Next.js configuration
├── package.json                          # Project name, scripts & dependencies
├── package-lock.json                     # Locked dependency tree
├── postcss.config.js                     # PostCSS configuration
├── tailwind.config.js                    # Tailwind CSS configuration & tokens
├── tsconfig.json                         # TypeScript compiler configuration
├── vercel.json                           # Vercel deployment configuration
├── .env.example                          # Environment variables template
├── .gitignore                            # Git ignore rules (excludes .env.local, .next, node_modules)
├── LICENSE                               # MIT License
├── README.md                             # Project overview, setup & documentation index
└── *.md                                  # 165 Enterprise architecture, API, AI & SRE specs
```

---

## ⚡ Tech Stack

- **Framework**: [Next.js 15](https://nextjs.org/) (`^15.1.4`, App Router) & [React 19](https://react.dev/) (`^19.0.0`)
- **Language**: [TypeScript](https://www.typescriptlang.org/) (`^5.7.2`)
- **Styling & Motion**: [Tailwind CSS](https://tailwindcss.com/) (`^3.4.17`), `clsx`, `tailwind-merge`, [Framer Motion](https://www.framer.com/motion/) (`^11.15.0`)
- **Icons & Charts**: [Lucide React](https://lucide.dev/) (`^0.469.0`), [Recharts](https://recharts.org/) (`^2.15.0`)
- **Authentication & SSR**: [Supabase](https://supabase.com/) (`@supabase/supabase-js`, `@supabase/ssr`)
- **Database Schema**: PostgreSQL DDL (`database/migration/V1__init_schema.sql`)
- **Testing & QA**: [TestSprite MCP](https://www.testsprite.com/) & Playwright Python test scripts (`testsprite_tests/`)
- **Hosting Config**: [Vercel](https://vercel.com/) (`vercel.json`)

---

## 🛠️ Getting Started & Installation

### Prerequisites
- **Node.js**: `18.18+`, `20.x`, or `22.x` LTS (verified with Node `v24.14.0` and npm `11.9.0`)
- **Package Manager**: `npm` (or `yarn` / `pnpm`)
- **Optional External Services**: Supabase project (for live Auth/OAuth) and OpenAI/Gemini API keys (for live LLM document synthesis)

### 1. Clone the Repository
```bash
git clone https://github.com/Vinod-Nex/AI-Agency-Operating-System.git
cd AI-Agency-Operating-System
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Configure Environment Variables (Optional)
Copy the template file to `.env.local`:
```bash
cp .env.example .env.local
```

| Variable | Required | Description |
| :--- | :---: | :--- |
| `NEXT_PUBLIC_SUPABASE_URL` | Optional | Your Supabase project URL. If omitted, middleware & auth fall back to local demo mode. |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Optional | Your Supabase anonymous public key. |
| `NEXT_PUBLIC_OPENAI_API_KEY` | Optional | OpenAI API key used by `lib/aiService.ts` (`gpt-4o-mini`). Falls back to built-in enterprise templates when unset. |
| `NEXT_PUBLIC_GEMINI_API_KEY` | Optional | Google Gemini API key placeholder for client configuration. |

> **Security Note:** `.env.local` and `.env*` files are excluded from Git via `.gitignore`. Never commit real API keys or tokens.

### 4. Optional Database Schema Setup
If connecting a PostgreSQL or Supabase database for backend persistence, apply the initial schema migration located at [`database/migration/V1__init_schema.sql`](database/migration/V1__init_schema.sql):
```bash
psql "$DATABASE_URL" -f database/migration/V1__init_schema.sql
```

### 5. Run the Development Server
```bash
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

### 6. Type-Check, Build & Production Launch
```bash
# TypeScript validation
npx tsc --noEmit

# Production build
npm run build

# Start production server
npm run start
```

---

## 🧪 Automated Testing

The [`testsprite_tests/`](testsprite_tests/) directory contains 30 automated Playwright/TestSprite test cases (`TC001`–`TC020`), the test plan ([`testsprite_frontend_test_plan.json`](testsprite_tests/testsprite_frontend_test_plan.json)), and execution reports ([`testsprite-mcp-test-report.md`](testsprite_tests/testsprite-mcp-test-report.md)).

---

## 📚 Enterprise Documentation Index

This repository includes **165 architectural, product, API, billing, AI, DevOps, SRE, and QA specifications** at the project root.

### 🧭 Product, Design & Core Architecture
- [Product Requirements Document](Product%20Requirements%20Document.md) — Core business requirements, personas, and scope.
- [UX Screen Inventory](UX%20Screen%20Inventory.md) — Complete screen inventory and user journeys.
- [DESIGN.md](DESIGN.md) — Design system, typography, colors, and component tokens.
- [ARCHITECTURE.md](ARCHITECTURE.md) — High-level platform architecture overview.
- [system_architecture.md](system_architecture.md) — C4 System Architecture, Container Diagrams, Sequence Flows, and NFR targets.
- [TECH_STACK.md](TECH_STACK.md) — Frontend, backend, database, and infrastructure technology decisions.
- [FOLDER_STRUCTURE.md](FOLDER_STRUCTURE.md) — Reference monorepo folder blueprint for full-stack expansion.
- [ACCEPTANCE_CRITERIA.md](ACCEPTANCE_CRITERIA.md) — Feature-by-feature Gherkin/functional acceptance criteria.
- [GIT_AND_RELEASE_STRATEGY.md](GIT_AND_RELEASE_STRATEGY.md) — Branching model, commit conventions, and release workflow.
- [knowledge_base.md](knowledge_base.md) — Internal platform knowledge base and operational guide.

### 🗄️ Database & Schema Architecture
- [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) — Core database schema specification.
- [DATABASE_EVOLUTION_PLAN.md](DATABASE_EVOLUTION_PLAN.md) — Schema versioning and evolution strategy.
- [entity_relationship_diagram.md](entity_relationship_diagram.md) — Mermaid ER diagram across organizations, users, clients, projects, and billing.
- [flyway_migrations.md](flyway_migrations.md) — Flyway SQL migration scripts (`V1`–`V4`) and validation rules.
- [database_scaling.md](database_scaling.md) — PostgreSQL partitioning, read replicas, and query scaling.

<details>
<summary><strong>🤖 AI Engine, LLM Providers & Prompt Engineering (13 specs)</strong></summary>

- [AI_ARCHITECTURE.md](AI_ARCHITECTURE.md) — AI orchestration pipeline and multi-provider architecture.
- [llm_provider_architecture.md](llm_provider_architecture.md) — Abstraction layer for OpenAI, Anthropic, and Gemini.
- [openai_gemini_integration.md](openai_gemini_integration.md) — OpenAI & Google Gemini integration specification.
- [provider_fallback_strategy.md](provider_fallback_strategy.md) — Multi-provider failover and circuit-breaker design.
- [ai_api_specification.md](ai_api_specification.md) — AI generation endpoints and streaming response contracts.
- [prompt_library.md](prompt_library.md) — Standardized prompt templates for proposals, SOWs, invoices, and Jira.
- [prompt_versioning.md](prompt_versioning.md) — Prompt registry, versioning, and A/B rollout controls.
- [conversation_memory.md](conversation_memory.md) — Context window and conversation memory management.
- [token_usage_tracking.md](token_usage_tracking.md) — Per-tenant token metering and quota enforcement.
- [cost_monitoring.md](cost_monitoring.md) — AI inference cost attribution and budget alerts.
- [ai_monitoring.md](ai_monitoring.md) — LLM latency, error rate, and quality telemetry.
- [ai_scaling_strategy.md](ai_scaling_strategy.md) — Rate limiting, queuing, and concurrent inference scaling.
- [ai_testing_guide.md](ai_testing_guide.md) — Prompt evaluation, regression testing, and mock testing.

</details>

<details>
<summary><strong>🔌 API Architecture & Specifications (15 specs)</strong></summary>

- [API_SPECIFICATION.md](API_SPECIFICATION.md) — Master REST API endpoint specification.
- [complete_api_integration_guide.md](complete_api_integration_guide.md) — End-to-end Next.js to backend integration guide.
- [api_integration_guide.md](api_integration_guide.md) — Client-server API integration workflow.
- [frontend_backend_mapping.md](frontend_backend_mapping.md) — Screen-by-screen UI to REST endpoint mapping.
- [frontend_api_client.md](frontend_api_client.md) — HTTP interceptors, query keys, and optimistic updates.
- [backend_service_mapping.md](backend_service_mapping.md) — Controller, service, repository, and DTO layer mapping.
- [api_contract.md](api_contract.md) — OpenAPI 3.1 contract, schemas, and status codes.
- [openapi_structure.md](openapi_structure.md) — Reusable OpenAPI component schemas and security definitions.
- [api_security_guide.md](api_security_guide.md) — OAuth2, OIDC, JWT refresh, RBAC, CORS, CSP, and rate limiting.
- [api_versioning_strategy.md](api_versioning_strategy.md) — URI versioning (`/api/v1`) and deprecation policy.
- [api_error_handling.md](api_error_handling.md) — RFC 7807 Problem Details and retryable error standards.
- [api_deployment_configuration.md](api_deployment_configuration.md) — API base URLs, feature flags, and CORS config.
- [api_monitoring.md](api_monitoring.md) — API SLA metrics, Prometheus counters, and health probes.
- [api_testing_guide.md](api_testing_guide.md) — REST Assured, Postman, MSW, and Playwright contract testing.
- [webhook_integration.md](webhook_integration.md) — Inbound/outbound webhook events and signature verification.

</details>

<details>
<summary><strong>💳 Billing, Subscriptions & Stripe Integration (15 specs)</strong></summary>

- [billing_architecture.md](billing_architecture.md) — SaaS billing engine and multi-tenant subscription architecture.
- [billing_api_specification.md](billing_api_specification.md) — Billing, checkout, and invoice REST endpoints.
- [billing_database_schema.md](billing_database_schema.md) — Subscriptions, invoices, and payment ledger DDL.
- [stripe_billing_implementation.md](stripe_billing_implementation.md) — Stripe Checkout, Billing Portal, and payment intents.
- [stripe_webhooks.md](stripe_webhooks.md) — Stripe webhook event handlers and idempotency.
- [subscription_plans.md](subscription_plans.md) — Starter, Professional, Agency Scale, and Enterprise tiers.
- [subscription_lifecycle.md](subscription_lifecycle.md) — Trials, upgrades, downgrades, dunning, and cancellations.
- [seat_based_billing.md](seat_based_billing.md) — Per-seat proration and team member licensing.
- [usage_based_billing.md](usage_based_billing.md) — AI token overage and metered usage billing.
- [customer_portal.md](customer_portal.md) — Self-serve billing portal and payment method management.
- [billing_security.md](billing_security.md) — PCI compliance, webhook signatures, and billing audit trails.
- [billing_deployment.md](billing_deployment.md) — Stripe environment setup and cutover configuration.
- [billing_monitoring.md](billing_monitoring.md) — MRR, churn, failed payment, and webhook monitoring.
- [billing_runbook.md](billing_runbook.md) — Billing incident triage and reconciliation procedures.
- [billing_testing_guide.md](billing_testing_guide.md) — Stripe CLI test clocks and webhook integration tests.

</details>

<details>
<summary><strong>🔗 Jira & Third-Party Integrations (14 specs)</strong></summary>

- [third_party_integrations.md](third_party_integrations.md) — Overview of AI, payment, communication, and dev integrations.
- [oauth_setup_guide.md](oauth_setup_guide.md) — OAuth 2.0 app configuration across external providers.
- [jira_integration.md](jira_integration.md) — Jira Cloud integration architecture.
- [jira_ai_workflows.md](jira_ai_workflows.md) — AI backlog breakdown and epic/story generation workflows.
- [jira_api_specification.md](jira_api_specification.md) — Jira REST integration endpoints and payloads.
- [jira_database_schema.md](jira_database_schema.md) — Synced Jira projects, issues, and sprint mapping tables.
- [jira_oauth_guide.md](jira_oauth_guide.md) — Atlassian OAuth 2.0 (3LO) token lifecycle guide.
- [jira_sync_strategy.md](jira_sync_strategy.md) — Bi-directional sync, conflict resolution, and polling fallback.
- [jira_webhook_guide.md](jira_webhook_guide.md) — Jira Cloud webhook registration and event processing.
- [jira_security.md](jira_security.md) — Scoped permissions, token encryption, and tenant isolation.
- [jira_deployment.md](jira_deployment.md) — Jira integration deployment and secrets configuration.
- [jira_monitoring.md](jira_monitoring.md) — Sync lag, API quota, and webhook failure monitoring.
- [jira_runbook.md](jira_runbook.md) — Jira sync recovery and rate-limit mitigation runbook.
- [jira_testing_guide.md](jira_testing_guide.md) — Mock Jira API and end-to-end story sync testing.

</details>

<details>
<summary><strong>🧩 Google Workspace & Admin Integrations (20 specs)</strong></summary>

- [google_workspace_integrations.md](google_workspace_integrations.md) — Master Google Workspace integration architecture.
- [gmail_integration.md](gmail_integration.md) — Proposal & invoice email dispatch via Gmail API.
- [google_calendar_integration.md](google_calendar_integration.md) — Client kickoffs & milestone scheduling.
- [google_chat_integration.md](google_chat_integration.md) — Automated workspace notifications in Google Chat.
- [google_contacts_integration.md](google_contacts_integration.md) — Client CRM contact synchronization.
- [google_docs_integration.md](google_docs_integration.md) — Exporting SOWs and proposals to Google Docs.
- [google_drive_integration.md](google_drive_integration.md) — Shared client deliverable folders in Drive.
- [google_forms_integration.md](google_forms_integration.md) — Client intake & onboarding forms.
- [google_meet_integration.md](google_meet_integration.md) — Meeting link creation & transcript ingestion.
- [google_sheets_integration.md](google_sheets_integration.md) — Financial & milestone reporting exports.
- [google_slides_integration.md](google_slides_integration.md) — Pitch deck & proposal slide generation.
- [google_tasks_integration.md](google_tasks_integration.md) — Action item sync from client meetings.
- [workspace_admin_integration.md](workspace_admin_integration.md) — Google Workspace Admin SDK directory sync.
- [workspace_api_specification.md](workspace_api_specification.md) — Workspace connector API endpoints.
- [workspace_database_schema.md](workspace_database_schema.md) — Workspace OAuth tokens & sync state schema.
- [workspace_security.md](workspace_security.md) — Least-privilege Google OAuth scopes & encryption.
- [workspace_deployment.md](workspace_deployment.md) — Google Cloud project & consent screen deployment.
- [workspace_monitoring.md](workspace_monitoring.md) — Workspace API quota & sync health metrics.
- [workspace_runbook.md](workspace_runbook.md) — Token revocation & quota error troubleshooting.
- [workspace_testing_guide.md](workspace_testing_guide.md) — Workspace connector integration & sandbox tests.

</details>

<details>
<summary><strong>⚙️ CI/CD, GitHub Actions & Quality Engineering (17 specs)</strong></summary>

- [ci_cd_setup.md](ci_cd_setup.md) — Master CI/CD architecture across GitHub Actions, Vercel, Railway & AWS.
- [github_actions_architecture.md](github_actions_architecture.md) — Workflow topology, reusable workflows, and runner setup.
- [github_actions_ci_cd.md](github_actions_ci_cd.md) — GitHub Actions CI/CD implementation specification.
- [frontend_ci_pipeline.md](frontend_ci_pipeline.md) — Next.js lint, TypeScript check, Jest, Playwright & bundle analysis.
- [backend_ci_pipeline.md](backend_ci_pipeline.md) — Spring Boot Java 21 build, JUnit 5, Flyway dry-run & JaCoCo.
- [database_ci_pipeline.md](database_ci_pipeline.md) — Flyway migration validation & schema drift checks.
- [deployment_pipeline.md](deployment_pipeline.md) — Preview, staging, and blue-green/canary production workflows.
- [security_pipeline.md](security_pipeline.md) — Snyk, CodeQL SAST, Trivy container scan, and SBOM generation.
- [quality_gates.md](quality_gates.md) — Coverage thresholds, Core Web Vitals budgets, and WCAG AA gates.
- [github_secrets.md](github_secrets.md) — GitHub Secrets inventory, rotation, and least-privilege access.
- [monitoring_pipeline.md](monitoring_pipeline.md) — Pipeline duration SLAs and Slack/Teams notifications.
- [pipeline_checklists.md](pipeline_checklists.md) — Pre-build, security scan, and release checklists.
- [release_strategy.md](release_strategy.md) — GitHub Flow, SemVer tagging, and automated release notes.
- [rollback_strategy.md](rollback_strategy.md) — Automated and emergency rollback procedures.
- [TESTING_STRATEGY.md](TESTING_STRATEGY.md) — Pyramid testing strategy across unit, integration, and E2E.
- [frontend_testing_prd.md](frontend_testing_prd.md) — Frontend QA test plan & acceptance specifications.
- [backend_testing_prd.md](backend_testing_prd.md) — Backend API & service test plan specifications.

</details>

<details>
<summary><strong>☁️ Production Deployment, Cloud Infrastructure & Security (27 specs)</strong></summary>

- [deployment_guide.md](deployment_guide.md) — Step-by-step production deployment guide.
- [deployment_vercel_railway.md](deployment_vercel_railway.md) — Option A: Vercel + Railway + AWS S3 deployment.
- [deployment_vercel_aws.md](deployment_vercel_aws.md) — Option B: Vercel + AWS ECS Fargate + RDS + ElastiCache.
- [docker_setup.md](docker_setup.md) — Docker Compose & multi-stage container setup.
- [infrastructure_architecture.md](infrastructure_architecture.md) — C4 deployment diagrams and environment topology.
- [infrastructure_scaling.md](infrastructure_scaling.md) — Compute, cache, and network auto-scaling architecture.
- [environment_strategy.md](environment_strategy.md) — Dev, QA, Testing, Staging, and Production environment mapping.
- [environment_variables.md](environment_variables.md) — Complete cross-environment variable inventory.
- [database_deployment.md](database_deployment.md) — PostgreSQL RDS, HikariCP pooling, and HA setup.
- [redis_deployment.md](redis_deployment.md) — Redis caching, sessions, rate limits, and queues.
- [storage_deployment.md](storage_deployment.md) — AWS S3 / Cloudflare R2 buckets, IAM, and pre-signed URLs.
- [scaling_strategy.md](scaling_strategy.md) — Auto-scaling rules across app, database, cache, and AI tiers.
- [technical_scaling_strategy.md](technical_scaling_strategy.md) — Long-term technical scaling bottlenecks & mitigations.
- [capacity_planning.md](capacity_planning.md) — Traffic modeling, compute sizing, and headroom targets.
- [backup_restore_strategy.md](backup_restore_strategy.md) — Automated snapshots, WAL archiving, and PITR recovery.
- [security_deployment.md](security_deployment.md) — TLS 1.3, WAF, CORS, CSP, CSRF, JWT, and OWASP controls.
- [security_guidelines.md](security_guidelines.md) — Application security engineering guidelines.
- [security_checklist.md](security_checklist.md) — Pre-release security audit checklist.
- [security_maturity_roadmap.md](security_maturity_roadmap.md) — SOC 2, ISO 27001, and zero-trust security roadmap.
- [production_checklist.md](production_checklist.md) — Production readiness verification checklist.
- [production_go_live_checklist.md](production_go_live_checklist.md) — Pre- and post-go-live operational gates.
- [production_launch_checklist.md](production_launch_checklist.md) — Cross-functional launch readiness checklist.
- [production_validation.md](production_validation.md) — Post-deploy smoke checks and synthetic validation.
- [go_live_runbook.md](go_live_runbook.md) — Cutover timeline and go-live execution runbook.
- [release_checklist.md](release_checklist.md) — Release candidate verification steps.
- [release_signoff.md](release_signoff.md) — Engineering, QA, and security release sign-off template.
- [rollback_plan.md](rollback_plan.md) — Production cutover rollback decision tree & execution.

</details>

<details>
<summary><strong>📊 Observability, SRE, Monitoring & Incident Response (20 specs)</strong></summary>

- [monitoring_and_logging.md](monitoring_and_logging.md) — Master observability, logging, and alerting spec.
- [observability_architecture.md](observability_architecture.md) — OpenTelemetry Collector and 3 Pillars architecture.
- [observability_strategy.md](observability_strategy.md) — Telemetry adoption and instrumentation roadmap.
- [logging_strategy.md](logging_strategy.md) — Structured JSON logging, correlation IDs, and audit logs.
- [log_retention_policy.md](log_retention_policy.md) — Log retention periods, PII redaction, and archiving.
- [monitoring_strategy.md](monitoring_strategy.md) — Full-stack APM across Next.js, Spring Boot, DB, and Redis.
- [grafana_dashboards.md](grafana_dashboards.md) — Specifications for 8 Grafana observability dashboards.
- [prometheus_metrics.md](prometheus_metrics.md) — Prometheus metric catalog (`http_server_requests_seconds`, HikariCP, AI).
- [alerting_strategy.md](alerting_strategy.md) — Alert rules, SEV1–SEV4 severity matrix, and escalation channels.
- [distributed_tracing.md](distributed_tracing.md) — OpenTelemetry tracing, span hierarchy, and W3C propagation.
- [security_monitoring.md](security_monitoring.md) — Failed login detection, RBAC alerts, and audit monitoring.
- [performance_monitoring.md](performance_monitoring.md) — Core Web Vitals, backend latency, and AI throughput tracking.
- [health_checks.md](health_checks.md) — Liveness/readiness probes and dependency health checks.
- [slo_strategy.md](slo_strategy.md) — Service Level Objectives (SLOs), SLIs, and error budgets.
- [incident_response.md](incident_response.md) — Incident classification, command roles, and communication.
- [incident_response_runbook.md](incident_response_runbook.md) — Escalation matrix, timeline, and postmortem/RCA template.
- [operational_runbooks.md](operational_runbooks.md) — Runbooks for API, DB, Redis, AI failover, and DR recovery.
- [operational_excellence.md](operational_excellence.md) — SRE operational review cadence and reliability practices.
- [operational_readiness.md](operational_readiness.md) — Operational readiness review (ORR) criteria.
- [hypercare_plan.md](hypercare_plan.md) — Post-launch hypercare monitoring and war-room plan.

</details>

<details>
<summary><strong>📈 Growth, Strategy & Launch Operations (9 specs)</strong></summary>

- [launch_dashboard.md](launch_dashboard.md) — Launch command center metrics and KPIs.
- [business_growth_strategy.md](business_growth_strategy.md) — GTM, acquisition, and agency expansion strategy.
- [financial_growth_roadmap.md](financial_growth_roadmap.md) — ARR, unit economics, and margin targets.
- [engineering_growth_plan.md](engineering_growth_plan.md) — Engineering hiring and squad scaling plan.
- [devops_maturity_roadmap.md](devops_maturity_roadmap.md) — Platform engineering & automation maturity phases.
- [customer_success_strategy.md](customer_success_strategy.md) — Agency onboarding, adoption, and retention playbooks.
- [post_launch_scaling_roadmap.md](post_launch_scaling_roadmap.md) — Post-launch feature & infrastructure roadmap.
- [risk_management.md](risk_management.md) — Technical, security, and commercial risk register.
- [success_metrics.md](success_metrics.md) — North-star KPIs and product adoption benchmarks.

</details>

---

## 📄 License

This project is open-source under the [MIT License](LICENSE).
