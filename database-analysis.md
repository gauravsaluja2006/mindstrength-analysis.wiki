# MindStrength Database: Data Modeling Analysis & Recommendations

## Executive Summary

After analyzing the 80+ tables in the MindStrength database DDL, I've identified significant data modeling issues that have likely contributed to performance problems, security vulnerabilities, maintenance difficulties, and scalability limitations. This document outlines specific problems and provides recommendations for a redesigned data architecture.

---

## Critical Issues Identified

### 1. Security Vulnerabilities

#### 1.1 Sequential Integer Primary Keys (IDOR Risk)
**Problem:** Nearly all tables use `serial` (auto-incrementing integers) as primary keys.

```sql
-- Examples from current schema:
create table users (id serial primary key, ...);
create table dataunit (id serial primary key, ...);
create table datasection (id serial primary key, ...);
```

**Risk:** Insecure Direct Object Reference (IDOR) attacks. Users can enumerate resources by incrementing IDs in URLs (e.g., `/user/123` → `/user/124`).

**Recommendation:** Use UUIDs as primary keys for all user-facing entities:
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ...
);
```

#### 1.2 No Encryption for Sensitive Data
**Problem:** Sensitive fields are stored as plain text:
- `users.password` - stored as text (hopefully hashed, but no constraint)
- `users.email` - PII stored unencrypted
- `users.phone` - PII stored unencrypted
- `autologinstringtoken.string_token` - authentication tokens in plain text
- `forgotpasswordtoken.token` - password reset tokens in plain text

**Recommendation:**
- Use `pgcrypto` extension for encryption at rest
- Implement column-level encryption for PII
- Ensure password hashing is enforced at the database level

#### 1.3 Missing Row-Level Security (Multi-Tenancy)
**Problem:** No row-level security policies. The `company` relationship exists but isn't enforced at the database level.

**Recommendation:** Implement PostgreSQL RLS policies:
```sql
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON users
    USING (company_id = current_setting('app.current_tenant')::integer);
```

---

### 2. Schema Design Problems

#### 2.1 Inconsistent Naming Conventions
**Problem:** The schema mixes multiple naming conventions:

| Convention | Examples |
|------------|----------|
| camelCase | `"createdAt"`, `"updatedAt"`, `"readAt"` |
| snake_case | `user_id`, `created_by`, `is_archived` |
| No separation | `cohortstats`, `questionprogress`, `unitperformance` |
| Abbreviated | `avgpi`, `avgaccuracy`, `perc` |

**Impact:**
- Requires quotes for camelCase columns in queries
- Confusing for developers
- Inconsistent API responses

**Recommendation:** Standardize on `snake_case`:
```sql
created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
updated_at TIMESTAMP WITH TIME ZONE
```

#### 2.2 Redundant/Duplicate Tables
**Problem:** Multiple tables serve similar purposes:

| Duplicate Pattern | Tables |
|-------------------|--------|
| User events tracking | `events`, `userevents`, `deleteduserevents`, `lastevent`, `usereventsaudit` |
| User-unit relationships | `learnerunits`, `dataunituser`, `dataunit_users__users_units`, `unitassignment` |
| User-group relationships | `usergroup`, `datagroup_users__users_professional_groups`, `professionalgroupuser` |

**Impact:**
- Data synchronization issues
- Complex queries with multiple JOINs
- Unclear single source of truth

#### 2.3 SailsJS Waterline ORM Artifacts
**Problem:** Many tables have Waterline-specific naming patterns that are awkward:
```sql
cohort_manager_users__users_manager_cohorts
cohort_users__users_cohorts
datachapter_units__dataunit_chapters
datagroup_users__users_professional_groups
dataunit_reviewers__users_review_units
dataunit_users__users_units
permissions_roles__roles_permissions
roles_users__users_roles
```

**Impact:**
- Hard to read and maintain
- Tightly coupled to obsolete ORM
- Poor self-documentation

---

### 3. Normalization Issues

#### 3.1 Denormalized Aggregates Stored as Text
**Problem:** Aggregate statistics stored as text strings:

```sql
-- cohortstats
avgpi text,
avgaccuracy text,
mostattemptedunitpi text,
completionperc text,

-- unitperformancestats
avgpi text,
avgaccuracy text,

-- userperformance
avgpi text,
avgaccuracy text,
completionperc text,
```

**Issues:**
- Cannot perform numeric operations without casting
- No validation of numeric format
- Precision loss potential

**Recommendation:** Use proper numeric types:
```sql
avg_performance_index NUMERIC(5,2),
avg_accuracy NUMERIC(5,2),
completion_percentage NUMERIC(5,2)
```

#### 3.2 JSON Blobs Without Structure
**Problem:** Heavy use of unstructured JSON columns:

```sql
-- ai_unit
ai_response json,
qf_response json,

-- datasection
content json,
referencedocs json,
post_content json,

-- dataquestion
content json,
explanation json,
static_content json,
correct_explanation json,
post_content json,
```

**Issues:**
- No schema validation
- Cannot index specific fields
- Difficult to query/filter
- No referential integrity

**Recommendation:** For structured data, normalize into separate tables. For truly flexible content, use `JSONB` with validation:
```sql
content JSONB CHECK (jsonb_typeof(content) = 'object'),
CONSTRAINT valid_content_schema CHECK (
    content ? 'type' AND content ? 'blocks'
)
```

#### 3.3 Composite Data in Single Columns
**Problem:** Lists stored as comma-separated strings:

```sql
-- dataquestion
image_tags text,  -- likely comma-separated

-- prompts
tags text,  -- "Comma-separated tags for the prompt"

-- dataquestion
answer_ids text,  -- in questionprogress table
```

**Recommendation:** Use proper array types or junction tables:
```sql
tags TEXT[] DEFAULT '{}',
-- or
CREATE TABLE question_tags (
    question_id INTEGER REFERENCES dataquestion(id),
    tag_id INTEGER REFERENCES tags(id),
    PRIMARY KEY (question_id, tag_id)
);
```

---

### 4. Missing Constraints & Referential Integrity

#### 4.1 Missing Foreign Key Constraints
**Problem:** Most relationships lack explicit foreign key constraints:

```sql
-- Missing FK examples:
create table audit (
    user_id integer  -- no FK to users
);

create table cohort (
    created_by integer  -- no FK to users
);

create table dataunit (
    created_by integer,  -- no FK to users
    group_id integer,    -- no FK to datagroup
    for_user integer,    -- no FK to users
    parent_unit integer  -- no FK to dataunit (self-reference)
);
```

**Impact:**
- Orphaned records possible
- No cascade delete/update behavior
- Data integrity relies entirely on application code

**Exceptions:** Only `pdf_extraction_*` tables and `pack_*` tables have proper FK constraints:
```sql
pdf_extraction_id integer REFERENCES pdf_extraction ON DELETE CASCADE
pack_id integer REFERENCES unit_pack
```

#### 4.2 Missing NOT NULL Constraints
**Problem:** Most columns allow NULL when they shouldn't:

```sql
-- users table
first_name text,     -- should be NOT NULL
last_name text,      -- should be NOT NULL
email text,          -- has UNIQUE but allows NULL
```

#### 4.3 Missing Check Constraints
**Problem:** No validation constraints:

```sql
-- No validation for:
-- - Email format
-- - Phone format
-- - Enum-like fields (event_type, question_type, section_type)
-- - Rating values
-- - Percentage ranges (0-100)
```

**Recommendation:**
```sql
email TEXT NOT NULL CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$'),
rating NUMERIC CHECK (rating >= 1 AND rating <= 5),
completion_percentage NUMERIC CHECK (completion_percentage >= 0 AND completion_percentage <= 100)
```

---

### 5. Missing Indexes

#### 5.1 Foreign Key Columns Without Indexes
**Problem:** Most foreign key columns lack indexes:

```sql
-- These FK-like columns need indexes:
userevents.user_id
userevents.unit_id
userevents.section_id
questionprogress.user_id
sectionprogress.user_id
audit.user_id
notifications.user_id
-- etc.
```

**Only indexed tables:**
```sql
-- Current indexes (very few):
create index qp_topic on questionprogress (user_id, unit_id, topic_id);
create index idx_pdf_extraction_chapter_id on pdf_extraction (chapter_id);
create index idx_pdf_extraction_created_by on pdf_extraction (created_by);
create index idx_prompts_* (multiple indexes)
```

#### 5.2 Missing Composite Indexes for Common Queries
**Likely query patterns that need indexes:**

```sql
-- User progress queries
CREATE INDEX idx_userevents_user_unit ON userevents(user_id, unit_id, created_at);
CREATE INDEX idx_sectionprogress_user_unit ON sectionprogress(user_id, unit_id);
CREATE INDEX idx_questionprogress_user_unit ON questionprogress(user_id, unit_id);

-- Content hierarchy
CREATE INDEX idx_datasection_topic ON datasection(topic_id, sort_id);
CREATE INDEX idx_dataquestion_section ON dataquestion(section_id, sort_id);
CREATE INDEX idx_datatopic_chapter ON datatopic(chapter_id, sort_id);
```

---

### 6. Audit Trail & Versioning Issues

#### 6.1 Incomplete Audit Implementation
**Problem:** Partial audit tables exist but are incomplete:

```sql
-- audit table exists but:
-- - Only stores JSON blob in 'log' column
-- - No structure for what changed
-- - No before/after values

create table audit (
    id serial primary key,
    log json,
    user_id integer
);

-- usereventsaudit exists but duplicates userevents structure
-- No audit for content changes (datasection, dataquestion, etc.)
```

**Recommendation:** Implement proper audit logging:
```sql
CREATE TABLE audit_log (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    table_name TEXT NOT NULL,
    record_id UUID NOT NULL,
    action TEXT NOT NULL CHECK (action IN ('INSERT', 'UPDATE', 'DELETE')),
    old_values JSONB,
    new_values JSONB,
    changed_by UUID REFERENCES users(id),
    changed_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    ip_address INET,
    user_agent TEXT
);
```

#### 6.2 No Content Versioning
**Problem:** Content tables lack versioning:

```sql
-- datasection has 'version' column but:
version text,  -- stored as text, not used properly
-- No history of changes
-- Edits overwrite previous content
```

**Recommendation:** Implement content versioning:
```sql
CREATE TABLE section_versions (
    id UUID PRIMARY KEY,
    section_id UUID REFERENCES sections(id),
    version_number INTEGER NOT NULL,
    content JSONB NOT NULL,
    created_by UUID REFERENCES users(id),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    is_published BOOLEAN DEFAULT FALSE,
    UNIQUE (section_id, version_number)
);
```

---

### 7. Performance Anti-Patterns

#### 7.1 Wide Tables with Many Columns
**Problem:** Several tables have too many columns:

```sql
-- dataquestion: 29 columns
-- dataunit: 28 columns
-- users: 26 columns
-- datasection: 18 columns
```

**Impact:**
- Slower full-row fetches
- Wasted I/O for partial reads
- Complex migrations

**Recommendation:** Decompose into focused tables:
```sql
-- Instead of one large users table:
CREATE TABLE users (id, email, password_hash, status);
CREATE TABLE user_profiles (user_id, first_name, last_name, phone, avatar_url);
CREATE TABLE user_preferences (user_id, enthusiasm_level, send_email, ...);
CREATE TABLE user_company_info (user_id, company_id, demo_role, ...);
```

#### 7.2 Stored Procedures (126 Mentioned)
**Problem:** The assessment mentions 126 stored procedures with complex logic.

**Issues:**
- Business logic split between application and database
- Difficult to test
- Version control challenges
- Performance overhead for complex operations

**Recommendation:** Move business logic to application layer, keep database procedures for:
- Complex reporting aggregations
- Data integrity triggers
- Bulk operations

---

### 8. Multi-Tenancy & Scalability

#### 8.1 No Tenant Isolation
**Problem:** Current schema has weak tenant separation:
- `company` table exists
- `users.company` column references it
- No enforcement of tenant boundaries

**Recommendation:** Implement proper multi-tenancy:

**Option A: Schema-per-tenant**
```sql
CREATE SCHEMA tenant_abc;
-- All tables replicated per tenant schema
```

**Option B: Row-level security (Recommended for this use case)**
```sql
-- Add tenant_id to all relevant tables
ALTER TABLE dataunit ADD COLUMN tenant_id UUID REFERENCES tenants(id);

-- Enable RLS
ALTER TABLE dataunit ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_policy ON dataunit
    USING (tenant_id = current_setting('app.tenant_id')::uuid);
```

---

## Recommended New Data Model

### Core Domain Entities

```
┌─────────────────────────────────────────────────────────────────┐
│                        TENANTS / ORGS                          │
├─────────────────────────────────────────────────────────────────┤
│ tenants                                                         │
│   - id (UUID, PK)                                               │
│   - name, slug, settings (JSONB)                                │
│   - created_at, updated_at                                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                          USERS                                  │
├─────────────────────────────────────────────────────────────────┤
│ users                      │ user_profiles                      │
│   - id (UUID, PK)          │   - user_id (FK)                   │
│   - tenant_id (FK)         │   - first_name, last_name          │
│   - email (encrypted)      │   - phone (encrypted)              │
│   - password_hash          │   - avatar_url                     │
│   - status                 │   - preferences (JSONB)            │
│   - created_at             │                                    │
├────────────────────────────┼────────────────────────────────────┤
│ user_roles                 │ user_sessions                      │
│   - user_id (FK)           │   - id (UUID)                      │
│   - role_id (FK)           │   - user_id (FK)                   │
│   - granted_at             │   - token_hash                     │
│   - granted_by (FK)        │   - ip_address, user_agent         │
│                            │   - expires_at                     │
└────────────────────────────┴────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    CONTENT HIERARCHY                            │
├─────────────────────────────────────────────────────────────────┤
│ units (courses)            │ chapters                           │
│   - id (UUID, PK)          │   - id (UUID, PK)                  │
│   - tenant_id (FK)         │   - unit_id (FK)                   │
│   - name, slug             │   - name, sort_order               │
│   - status (enum)          │   - status                         │
│   - created_by (FK)        │                                    │
├────────────────────────────┼────────────────────────────────────┤
│ topics                     │ sections                           │
│   - id (UUID, PK)          │   - id (UUID, PK)                  │
│   - chapter_id (FK)        │   - topic_id (FK)                  │
│   - name, sort_order       │   - type (enum)                    │
│                            │   - sort_order                     │
├────────────────────────────┴────────────────────────────────────┤
│ section_versions (content versioning)                           │
│   - id (UUID, PK)                                               │
│   - section_id (FK)                                             │
│   - version_number                                              │
│   - content (JSONB - validated schema)                          │
│   - is_published, published_at, published_by                    │
│   - created_at, created_by                                      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      ASSESSMENTS                                │
├─────────────────────────────────────────────────────────────────┤
│ questions                  │ answers                            │
│   - id (UUID, PK)          │   - id (UUID, PK)                  │
│   - section_id (FK)        │   - question_id (FK)               │
│   - type (enum)            │   - content (JSONB)                │
│   - content (JSONB)        │   - is_correct                     │
│   - explanation (JSONB)    │   - sort_order                     │
│   - settings (JSONB)       │                                    │
│   - sort_order             │                                    │
└────────────────────────────┴────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    LEARNER PROGRESS                             │
├─────────────────────────────────────────────────────────────────┤
│ enrollments                │ progress_events                    │
│   - id (UUID, PK)          │   - id (UUID, PK)                  │
│   - user_id (FK)           │   - enrollment_id (FK)             │
│   - unit_id (FK)           │   - section_id (FK)                │
│   - status (enum)          │   - question_id (FK, nullable)     │
│   - enrolled_at            │   - event_type (enum)              │
│   - completed_at           │   - data (JSONB)                   │
│                            │   - created_at                     │
├────────────────────────────┼────────────────────────────────────┤
│ question_attempts          │ progress_snapshots                 │
│   - id (UUID, PK)          │   - id (UUID, PK)                  │
│   - enrollment_id (FK)     │   - enrollment_id (FK)             │
│   - question_id (FK)       │   - snapshot_date                  │
│   - answer_id (FK)         │   - metrics (JSONB)                │
│   - is_correct             │   - computed_at                    │
│   - time_spent_seconds     │                                    │
│   - attempt_number         │                                    │
│   - created_at             │                                    │
└────────────────────────────┴────────────────────────────────────┘
```

### Key Improvements in New Model

| Aspect | Current | Proposed |
|--------|---------|----------|
| **Primary Keys** | Serial integers | UUIDs |
| **Naming** | Mixed (camelCase, snake_case) | Consistent snake_case |
| **Foreign Keys** | Mostly missing | All enforced |
| **Indexes** | ~5 total | Comprehensive coverage |
| **Audit Trail** | Partial JSON blobs | Structured change tracking |
| **Content Versioning** | None | Full version history |
| **Multi-tenancy** | None | RLS-based isolation |
| **Encryption** | None | Column-level for PII |
| **Validation** | None | CHECK constraints |

---

## Migration Strategy

### Phase 1: Foundation (Month 1)
1. Create new schema with proper structure
2. Set up UUID generation
3. Implement RLS policies
4. Create migration scripts for core entities

### Phase 2: Data Migration (Month 2)
1. Create ID mapping tables (old serial → new UUID)
2. Migrate users, tenants, roles
3. Migrate content hierarchy
4. Verify referential integrity

### Phase 3: Progress & Events (Month 3)
1. Migrate historical events data
2. Consolidate duplicate tables
3. Compute aggregate snapshots
4. Validate data accuracy

### Phase 4: Cleanup (Month 4)
1. Run parallel systems
2. Validate application queries
3. Archive old tables
4. Remove deprecated structures

---

## Immediate Actions

1. **Security (Critical)**
   - Add foreign key constraints to prevent orphans
   - Index all FK columns
   - Review password hashing implementation

2. **Performance (High)**
   - Add missing indexes based on query patterns
   - Analyze and optimize slow queries
   - Consider materialized views for aggregates

3. **Data Integrity (High)**
   - Add NOT NULL constraints where appropriate
   - Add CHECK constraints for enums
   - Clean up orphaned records

4. **Documentation (Medium)**
   - Document current schema
   - Map table relationships
   - Identify deprecated tables

---

## Conclusion

The current database schema reflects 9-10 years of organic growth with a SailsJS ORM that imposed unusual naming conventions. The lack of foreign keys, indexes, and constraints has likely caused:

- **Performance degradation** as data volume grew
- **Data integrity issues** from missing constraints
- **Security vulnerabilities** from predictable IDs and missing encryption
- **Maintenance burden** from duplicate/redundant tables
- **Scalability limitations** from poor multi-tenancy support

A complete redesign with modern PostgreSQL features (UUID PKs, JSONB with validation, RLS, proper constraints) will provide a solid foundation for the next decade of the platform's growth.
