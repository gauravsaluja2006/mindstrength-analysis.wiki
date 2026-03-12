# Research: Content Model & Editor for AI, Versioning, and Workflows

## 1. Why This Matters for MindStrength

- Initiatives, modules, exercises, and learning content are the core of the product.
- Current setup (EditorJS, JSON-only, no versioning) limits:
  - **AI features** (suggestions, rewrites, summarization).
  - **Reuse** of content pieces (e.g. on Initiative Hub).
  - **Audit and compliance** (who changed what, when).
  - **Collaboration** (multiple editors, approvals).
- A clear content model and editor choice will affect Phase 1 (foundation) and Phase 2 (UX & content) of the rebuild.

---

## 2. Content Model: What to Decide

### 2.1 Storage Format

| Option | Pros | Cons |
|--------|-----|-----|
| **JSON (block-based)** | Flexible structure; maps to block editors (EditorJS, TipTap, Lexical). | Harder to reuse “chunks” in other contexts (e.g. IH); AI often prefers text. |
| **HTML** | Easy to render anywhere; good for AI (plain text + structure). | Need to sanitize and control allowed tags; versioning stores larger payloads. |
| **Markdown** | Lightweight; great for AI and reuse; easy to diff. | Less rich structure out of the box; some editors need an HTML/MD layer. |
| **Hybrid (e.g. HTML/MD + JSON metadata)** | Structure for editor + metadata for AI, versioning, and reuse. | Slightly more design work up front. |

**Recommendation:** Prefer a **hybrid**: store a **primary format** (HTML or Markdown) for the “body” so you can reuse and feed AI easily, plus **JSON metadata** (blocks, types, permissions, tenant) for the editor and features. If you must stay block-based, ensure you can **export to HTML/Markdown** for IH and AI.

### 2.2 Granularity (Pieces vs Whole Document)

- **Document-level only:** One blob per initiative/module. Simple, but hard to reuse a single section in IH or to run AI on a small part.
- **Block/section-level:** Content split into blocks or sections (each with an ID, type, and optional version). Enables:
  - Reuse of specific blocks in Initiative Hub.
  - AI operating on a single section.
  - Finer-grained permissions and versioning later.

**Recommendation:** Design for **block/section-level** IDs and types from the start, even if v1 only versions at document level. That keeps the door open for AI and IH reuse without a big migration later.

### 2.3 Versioning

- **What to store:** Previous versions of content (full snapshot or diff).
- **What to track:** `version_number`, `created_at`, `created_by`, optional `status` (draft / in_review / published).
- **Where:** Either in the same table (e.g. `content_versions`) or a dedicated version store keyed by content ID + version.

**Recommendation:** Use a **versions table** (or equivalent) keyed by content ID; store full snapshot or diff per version; always record user and timestamp for audit.

### 2.4 Multi-Tenancy and Reuse

- Every content row (and version) should be scoped by **tenant_id** (or equivalent).
- If you want **shared templates** across tenants, define a clear model (e.g. global template library vs tenant-specific copies).
- For **reuse in Initiative Hub:** if content is stored as HTML/Markdown (or exportable to it), IH can render by content ID or slug without re-parsing JSON.

---

## 3. Editor: What to Evaluate

### 3.1 Must-Haves

- **Output format:** Can produce HTML and/or Markdown (or a stable JSON that you can convert) so you can reuse in IH and feed AI.
- **Structured data:** Blocks or sections with types so you can apply permissions, versioning, and AI per block later.
- **Extensibility:** Custom blocks, toolbars, and hooks so you can add AI actions (suggest, rewrite, summarize) without forking the editor.

### 3.2 Nice-to-Haves

- **Collaborative editing:** Real-time multi-user (e.g. CRDT/Yjs). Can be Phase 2 if needed.
- **View-only / permissions:** Read-only or restricted editing by role; comment-only mode.
- **Comments / annotations:** For review workflows (can be Phase 2).

### 3.3 Options to Research

| Editor | Notes |
|--------|--------|
| **TipTap** | React-friendly; ProseMirror under the hood; extensible; can output HTML/JSON; good for custom AI toolbars. |
| **Lexical** | Meta’s framework; modern; extensible; good for custom nodes and AI; output in your control. |
| **Plate** | Rich editor built on Slate; plugin-based; can align with block-based + HTML export. |
| **EditorJS** | Block-based; JSON output. If you keep it, add a **pipeline** to export to HTML/MD for IH and AI so you’re not locked to JSON-only. |

**Recommendation:** Shortlist **TipTap** and **Lexical**; prototype one “initiative” or “module” flow with:
- A few block types (paragraph, heading, list, custom “exercise” block).
- Export to HTML or Markdown.
- One AI action (e.g. “improve this paragraph”) to validate the integration path.

---

## 4. AI Integration (High Level)

- **Input to AI:** Prefer **plain text or Markdown** (or sanitized HTML) for prompts; use block/section boundaries so the model knows scope.
- **Output from AI:** Parse back into your content model (e.g. insert/replace blocks or HTML/MD); run through same validation and sanitization as manual edits.
- **Audit:** Log AI-generated edits like any other edit (user = “system” or “AI”, with optional human approver).

---

## 5. Workflows (Future / Phase 2)

- **Draft → In review → Published:** Store `status` on the content or version; use permissions to who can move states.
- **Approvals:** Optional “approved_by” and “approved_at” on versions; comments can live in a separate table or as annotations.
- **Scheduling:** Optional “publish_at” for future go-live; a cron or job can flip status when the time comes.

Design the **content and version tables** so these fields can be added without a redesign.

---

## 6. Summary Table

| Area | Recommendation |
|------|-----------------|
| **Storage format** | Hybrid: HTML or Markdown for body + JSON metadata; or block-based with export to HTML/MD. |
| **Granularity** | Block/section-level IDs and types for reuse and AI. |
| **Versioning** | Dedicated versions table/store; full snapshot or diff; always who + when. |
| **Multi-tenant** | All content and versions scoped by tenant_id. |
| **Editor** | Shortlist TipTap and Lexical; ensure HTML/MD output and extensibility for AI. |
| **AI** | Feed AI with text/MD; write back through same validation; audit AI edits. |
| **Workflows** | Design for status and approval fields; add scheduling and collaboration in Phase 2. |