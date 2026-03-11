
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