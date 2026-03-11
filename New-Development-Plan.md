
# MindStrength Platform — Development Plan & Estimate

**Total duration: 6 months**

---

## Phase 1 — Foundation (Months 1–2)

Focus on:
- AI First structure to help accomodate our new AI related functionalities
- A better editor to accomodate AI based capabilities (Doesn't have to be JSON. Can be HTML or MD editor content if we can use the pieces of content separately on IH)
- Better Audits, Nothing gets permanently deleted from the system
- Complete automation testing because currently having so many features it has become difficult to ensure every functionality is working fine without any bugs
- Also need to build a complete documentation of the product, with all business rules and how to guides, so that no logic gets missed and also testing becomes easier for new people.

| What we’ll do | What you get |
|---------------|--------------|
| Build the new, unified system core | One reliable system instead of two separate backends |
| Strengthen security (logins, data access, secrets) | Better protection for your data and your clients’ data |
| Set up the new database structure | Safer, faster data handling and room to grow |
| Put basic monitoring in place | We can spot and fix issues before they affect users |

**Outcome:** A solid, secure base that the rest of the platform will run on.

---

## Phase 2 — User Experience & Content (Months 3–4)

Focus on:
- Better AI integration to help create initiatives and new content easily and also better
- Have AI edit and suggest functionalities to improve existing content and assist content team
- Consistent branding and design across all frontend products. Currently they are all different.
- Figure out way to migrate existing content to newer format

| What we’ll do | What you get |
|---------------|--------------|
| Bring all apps (IDC, Initiative Hub, User Management, SkyView) onto one consistent design | Same look and feel everywhere; easier for users to learn |
| Improve content creation and editing | Smoother content updates and fewer limitations |
| Move existing content into the new system | No loss of current data; everything in one place |
| Add automated checks before each release | Fewer bugs and more stable updates |

**Outcome:** A single, consistent experience and content ready for go‑live.

---

## Phase 3 — Still planning

| What we’ll do | What you get |
|---------------|--------------|
| Run the old and new systems side by side and migrate users gradually | Go-live without big-bang disruption or downtime |

**Outcome:** New platform live, old system retired, with a clear path for future improvements.


Main improvements (in plain terms)
- Security: Logins and access controls are strengthened; sensitive data is encrypted; we move from simple numeric IDs to non-guessable IDs (e.g. UUIDs) so one user can’t access another’s data by changing a number in the URL.
- Single backend: One backend instead of two (Sails + Nest) means one place to fix bugs, add features, and apply security updates.
- Nothing truly deleted: Soft deletes and audit history so we can see who changed what and when, and recover if something is removed by mistake.
- Faster, more stable releases: Automated tests and checks before each release reduce the chance of breaking existing functionality.
- Content that works with AI: A content model and editor that support AI-assisted creation, editing, and suggestions without fighting the current JSON-only setup.
- Unified frontend: One shared component set and design so all four apps feel like one product and are easier to update.
- Documentation: Product and business-rules documentation so onboarding and testing are easier and less dependent on a few people.



# Development Items List

## Foundation & Environment

1. **Create NestJS backend project** — Single backend; structure for modules, config, and env-based settings.

2. **Set up Docker and dev environment** — Docker Compose (or similar) so anyone can run PostgreSQL (and any other services) locally with one command; document in README.

3. **Set up database migrations** — Migration tool (e.g. TypeORM, Prisma, or dedicated migration runner) so schema changes are versioned, repeatable, and runnable in every environment.

4. **Secure storage for keys and secrets** — Local: e.g. `.env` (gitignored) and/or local secret manager. Production: e.g. AWS Secrets Manager / Parameter Store (or equivalent). No secrets in code or in repo.

5. **QA / Dev environments and pipelines** — Dedicated QA (and optionally Dev) environments; nothing goes to production without going through a defined pipeline (build → test → deploy to QA → promote to prod).

---

## Database & Security

6. **Database encryption** — Plan for encryption of sensitive data: either in-app (encrypt before write, decrypt after read) and/or at rest (e.g. PostgreSQL TDE or provider-level encryption). Document which fields are encrypted and how.

7. **Prevent SQL injection** — Use only parameterized queries / ORM; no raw SQL with string interpolation; review any existing raw SQL or stored procedures and refactor or wrap safely.

8. **Use non-guessable IDs (e.g. UUIDs)** — Replace incremental integer IDs for user-facing or sensitive resources so URLs and APIs don't allow guessing other tenants' or users' data.

9. **Multi-tenancy design** — Single deployment of frontend and backend serving multiple clients. Choose approach: tenant ID on all tenant-scoped tables vs separate DB/schema per tenant; document and implement consistently (auth, queries, migrations).

10. **Soft delete** — Deletes set a "deleted at" (and optionally "deleted by") flag; no physical delete for business data so it can be audited and restored if needed.

11. **Audit trail** — Record who did what and when (create/update/delete, key actions); queryable and retainable for compliance and support.

---

## Backend Application

12. **Authentication and authorization** — Modern auth (e.g. JWT or session-based) and role/permission model; every API checks tenant + user permissions; no access based only on "knowing" an ID.

13. **Monitoring and logging** — Structured logs (e.g. JSON); correlation IDs for requests; integration with a logging/monitoring stack (e.g. CloudWatch, Datadog, or similar) so we can trace errors and behavior end-to-end.

14. **Rate limiting and protection** — Rate limits and throttling on APIs (and optionally on expensive operations) to protect against abuse and overload; consider per-tenant limits if multi-tenant.

---

## Frontend

15. **Next.js frontends with shared UI** — Use Next.js for all apps (IDC, Initiative Hub, User Management, SkyView); single repo or monorepo with a shared component library so design and behavior are consistent.

16. **Shared component library / Storybook** — Reusable components in a shared package; Storybook (or similar) for development and documentation; design tokens for branding and theming.

17. **Single deployment, multiple apps** — One frontend build/deployment that serves all four products (routes or subpaths); shared auth and layout; tenant/client context from login or URL.

---

## Content & Editor

18. **Editor research and decision** — Evaluate editors for: AI support (suggestions, summarization, generation), collaborative editing, view-only and permission modes, and output format (e.g. HTML/Markdown for reuse in Initiative Hub). Document choice and rationale.

19. **Content model and versioning** — Content stored in a format that supports reuse and optional versioning (e.g. versions per piece of content) so we can track history and support AI features.

---

## Quality & Process

20. **Automated testing** — Unit tests for critical logic; integration tests for APIs and DB; E2E for main user flows. Run on every PR; no functionality should regress while new development continues.

21. **Documentation and user stories** — Document functionality and business rules (e.g. in Confluence or similar); capture work as user stories (e.g. in Jira) with acceptance criteria so development and QA are aligned.

22. **API documentation** — OpenAPI (Swagger) or similar for all public APIs; generated from code where possible; used by frontend and QA.

---

## AI & Maintainability

23. **Skill files for AI/LLM-assisted development** — Curated skill files (e.g. for Cursor/Codex) that describe security principles, patterns, and conventions so AI-generated code stays aligned with our standards.

24. **Caching strategy** — Identify read-heavy, tenant-safe data; add caching (e.g. in-memory or Redis) with clear invalidation rules so performance scales without serving stale data across tenants.

---

## Optional / Later

25. **Content migration plan** — How existing content (e.g. from current editor/JSON) will be migrated to the new format and editor; mapping, scripts, and validation steps.

26. **Analytics and reporting** — Basic usage/analytics and reporting (e.g. dashboards or exports) so the business can see usage and value; can start minimal and expand in a later phase.

---

## Summary Table

| # | Item |
|---|------|
| 1 | Create NestJS backend project |
| 2 | Set up Docker and dev environment |
| 3 | Set up database migrations |
| 4 | Secure storage for keys and secrets (local + production) |
| 5 | QA/Dev environments and "no prod without pipeline" |
| 6 | Database encryption (app and/or DB) |
| 7 | Prevent SQL injection (parameterized/ORM only) |
| 8 | Non-guessable IDs (e.g. UUIDs) |
| 9 | Multi-tenancy design (single deployment) |
| 10 | Soft delete |
| 11 | Audit trail |
| 12 | Authentication and authorization |
| 13 | Monitoring and structured logging |
| 14 | Rate limiting and protection |
| 15 | Next.js frontends + shared UI |
| 16 | Shared component library / Storybook |
| 17 | Single frontend deployment, multiple apps |
| 18 | Editor research (AI, collaborative, permissions) |
| 19 | Content model and versioning |
| 20 | Automated testing (unit, integration, E2E) |
| 21 | Documentation and user stories (Jira/Confluence) |
| 22 | API documentation (OpenAPI) |
| 23 | Skill files for AI/LLM and security |
| 24 | Caching strategy |
| 25 | Content migration plan (optional/later) |
| 26 | Analytics and reporting (optional/later) |