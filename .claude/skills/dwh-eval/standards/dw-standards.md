# DWH Standards Reference

Sourced from DESIGN.v02.md. All rules are tagged with severity tier.
Severity tiers are defined in §12 at the bottom of this file.

---

## §5 Standards — Data Warehouse

### §5.1 Structural standards

#### §5.1.1 Header block — Major (a) / Minor (b)

Every database object (table, view, stored procedure, function) must carry a structured header
block containing: Author, Date created, Purpose/description, GitHub repo reference.

Revision history in code comments is discouraged — version control is the source of truth.

| Sub-rule | Severity |
|---|---|
| (a) Header block missing entirely (no comment block in the first ~20 lines) | **Major** |
| (b) Header block present but incomplete (missing one or more of the four required elements) | **Minor** |

**Detection:** scan the first 20 lines of each object file for a comment block. Check for all
four required elements within it.

---

#### §5.1.2 Schema as architectural boundary — Must Have

The codebase must include architecturally-distinct schemas for each of:
- Replica abstraction layer(s)
- Configuration
- Reference data / lookups
- Point-in-time snapshot datasets
- Historical archives

These must not be folded into general topical schemas. Schema names must communicate function.

**Detection:** inventory all schemas. Report any of the five required purposes that have no
dedicated schema.

---

#### §5.1.3 Source-system identification — Must Have

Two-tier model required:
- `SrcSysTypeID` — identifies the *kind* of system (e.g. Symphony EPR). Lives in `Lookups.SourceSystemTypes`.
- `SrcSysID` — identifies the *specific instance*. Lives in the configuration schema (e.g. `LocalConfig.SourceSystems`).

`SrcSysID` should be the leading column of the primary key on every Warehouse table where
source attribution is meaningful.

**Detection:** check for `SrcSysTypeID` and `SrcSysID` patterns. Check PK column ordering on
warehouse tables.

---

#### §5.1.4 Audit-column tail convention — Must Have

Tables must carry these audit columns at the tail of the row, in this order:
`CreatedByID`, `CreatedByCode`, `CreatedByName`, `CreatedDttm`,
`UpdatedByID`, `UpdatedByCode`, `UpdatedByName`, `UpdatedDttm`, `LastRetrieved`

Referential integrity columns at the start of the row; CRUD/data columns at the end.

**Detection:** for each table definition, check that the last columns match this sequence.

---

#### §5.1.5 Multi-value field pattern — Major

For one-to-many sub-records needing a stable primary key, the `MvIx` / `MvRevIx` pattern
is the standard. Documentation must explain their use in extended properties.

**Detection — textual fingerprints (these indicate the pattern is needed but not used):**
- `MAX()` or `MIN()` over a grouping joined back to the detail of the same table
- Examples:
  - `WHERE EncounterDateTime = (SELECT MAX(EncounterDateTime) FROM ... WHERE PatientID = pat.PatientID)`
  - `INNER JOIN (SELECT PatientID, MAX(EncounterDateTime) AS MaxDt FROM ...) latest ON ...`
  - Update patterns flagging the latest record per group via correlated subqueries

The refactor is to add the index column to the table itself, populated once during the build.

---

#### §5.1.6 Naming convention consistency — Warning (Guiding Principle)

The codebase must use one consistent naming convention. Permitted conventions:
PascalCase, camelCase, snake_case, kebab-case, or PascalCase-with-snake-transitions-on-acronyms
(e.g. `RTT_18Weeks_PTL`).

Object prefixes (recommended): stored procedures `usp`, functions `fn`/`ufn`,
tables and in-warehouse views — no prefix (except `vw_` for replica abstraction views per §5.1.9).

**Detection:** identify the dominant convention in use; report deviations.

---

#### §5.1.7 Multi-instance-aware replica abstraction views — Major

When two or more `SrcSysID`s share the same `SrcSysTypeID`, the replica abstraction layer must
reconcile across instances via `UNION ALL` with `SrcSysID`-tagged casts, exposing a single
multi-instance-aware view.

**Code smells indicating violation:**
- `UNION` or `UNION ALL` *within downstream warehouse code* that reconciles replica abstraction views
- Same operation performed against two replica abstraction views from two different per-source-system-type schemas

**Detection:** pattern-match against replica abstraction view names in downstream code.

---

#### §5.1.8 Square brackets — Warning

Square brackets around object names should be removed wherever possible.
Visual noise reduction is an explicit goal.

**Detection:** flag occurrences of `[objectname]` syntax (excluding four-part names, which are
covered by §5.1.9).

---

#### §5.1.9 Three-part and four-part naming — Major

Three-part names (`database.schema.object`) and four-part names (`[server].database.schema.object`)
must not appear in object code. Cross-database and cross-server references must be abstracted
via replica abstraction views.

Rules for the replica abstraction layer:
- Lives in its own architecturally-distinct schema
- Views are prefixed `vw_` (the only views carrying an object-type prefix)
- Each external source system *type* gets its own dedicated schema (e.g. `Symphony`, `EPIC`)
- Views use `SrcSysID` to differentiate instances of the same system type

**Detection note:** linked-server names are always wrapped in square brackets — `[*]....`
is a clean fingerprint of a four-part name.

---

#### §5.1.10a Object schema placement — Warning

Objects must live in a purpose-specific schema (not `dbo` or the user's default schema),
unless temporary.

**Detection:** flag objects in `dbo` or without an explicit schema.

---

#### §5.1.10b Column qualification by mnemonic — Major

All column references in SQL statements must be qualified by the source object's mnemonic alias.
All objects in `FROM` and `JOIN` clauses must use a short mnemonic alias.

Rule of thumb: first 3 letters of the table name, or first letter of each word for multi-word names.
Exception: single-table queries are exempt.
Collision handling: when the rule of thumb produces a collision, developer chooses the fallback.
Flag collisions for review.

**Detection:** scan for unqualified column references in SELECT, ON, WHERE, GROUP BY, HAVING,
ORDER BY clauses (excluding single-table queries).

---

#### §5.1.10c Table mnemonic consistency across the codebase — Minor

The same table must use the same mnemonic alias every time it appears across the entire codebase.

**Rationale:** consistency enables copy-paste of joins and column references between objects.

**Detection:** build a mnemonic dictionary by scanning the codebase. Report any object whose
mnemonic deviates from its codebase-wide consensus.

---

#### §5.1.11 "Run me" comment — Warning

Every stored procedure, scalar function, and table-valued function must include a commented
invocation statement at the top:
- Procedures: `EXEC schema.uspProcName @Param1 = ..., @Param2 = ...`
- Functions: `SELECT schema.fnFunctionName(...)` or `SELECT * FROM schema.tvfFunctionName(...)`

Procedures with multiple parameter combinations should include multiple "Run me" comments.

**Detection:** check for a commented `EXEC` or `SELECT` invocation near the top of each object.

---

#### §5.1.12 Vertical alignment — Must Have

SQL statements must align vertically across multiple axes:
- Clause keywords (`SELECT`, `FROM`, `INNER JOIN`, `LEFT JOIN`, `WHERE`, `GROUP BY`, `HAVING`,
  `ORDER BY`) align to the left
- Object references in `FROM`/`JOIN` align to the first tab stop after `INNER JOIN`/`GROUP BY`
- Mnemonic aliases align to their own column
- `ON` clauses align across joins
- Comparison operators in `WHERE` and `HAVING` align
- `SELECT` list columns align to the position after `SELECT`

Reference example:
```sql
SELECT      pat.PatientID,
            pat.FirstName,
            pat.Surname,
            att.AttendanceDateTime
FROM        Warehouse.Patient    pat
INNER JOIN  Warehouse.Attendance att     ON  att.PatientID = pat.PatientID
WHERE       att.AttendanceDate           >=  @StartDate
```

Tabs are used for alignment. SQLFluff does not natively support this level of alignment —
enforced by this skill directly.

---

#### §5.1.13 Section header blocks within procedures — Major

Long procedures must be broken into clearly delimited sections using comment header blocks.
Major and minor subsections must be visually distinguishable through indentation.

Severity matches §5.1.1 — code accessibility for unfamiliar maintainers is a governance concern.

**Detection:** flag procedures above a length threshold (suggest: 100 lines) that lack comment
header block delimiters.

---

#### §5.1.14 Indentation for control flow — Warning

Conditional blocks, `BEGIN/COMMIT/ROLLBACK TRANSACTION` blocks, and `TRY/CATCH` blocks must
be indented to reflect their nesting.

**Detection:** scan for `IF`/`BEGIN`/`TRY` blocks and check indentation of enclosed statements.

---

#### §5.1.15 In-code commenting — multiple severities

**(a) SQL statement purpose comments — Major**
Every SQL statement must be preceded by a brief comment describing its purpose.

**(b) Complex concept comment block — Warning**
Complex concepts must carry a comment block explaining them.
Detection: heuristic — flag procedures with high other-rule violation density and minimal
explanatory commenting.
Diagram trigger: when a comment block explaining a concept exceeds 4 lines, suggest representing
it as a diagram instead (Mermaid, decision tree, etc.).

**(c) Right-margin filter rationale comments — Warning**
`WHERE` clause filter rationale should appear as inline comments, indented to a consistent
vertical line to the right of the clause.

Reference example:
```sql
WHERE   att.AttendanceDate  >=  @StartDate    -- limit to reporting period
AND     att.IsCancelled     =   0             -- exclude cancelled attendances
AND     pat.IsTestPatient   =   0             -- exclude test patient records
```

---

#### §5.1.16 Metadata descriptions on data objects — Major

Every table, view, and column (including view columns) must carry a non-empty `MS_Description`
extended property.

**Why this matters:** enables LLMs and AI agents to navigate the data model accurately; acts as
documentation for human consumers; forces deliberate thought about what each column means at
creation time.

**Scope:** tables (table + every column), views (view + every output column).
Out of scope here: stored procedures, functions, parameters, schemas (covered by §5.1.17).

**Detection:** check for non-empty `MS_Description` on all in-scope objects.
Presence-only check — description content quality is not assessed.

---

#### §5.1.17 Metadata descriptions on procedural objects — Minor

Stored procedures, functions, parameters, and schemas should also carry `MS_Description`
extended property descriptions.

**Severity is Minor** because procedures already carry primary documentation in the header block
(§5.1.1), and parameter documentation is partially duplicative with header-block parameter sections.

**Detection:** same mechanism as §5.1.16 — presence-only check.

---

#### §5.1.18 Foreign-key relationships documented in metadata — Major

Where a column participates in a join representing a foreign-key-equivalent relationship,
the column's `MS_Description` must mention the parent table and column in prose.

Example: `"Foreign key to Warehouse.Patient.PatientID. Identifies the patient associated with this encounter."`

**Why this matters:** §5.2.4(b) discourages enforced FK constraints. Without metadata documenting
the conceptual relationships, an LLM or new developer cannot trace which column relates to which
table without inspecting every join in the codebase.

**Detection — usage-driven:**
For each `JOIN` condition of the form `tableA.colA = tableB.colB`:
1. Identify the child side (typically where the column is not the primary key).
2. Read the `MS_Description` on the child column.
3. If the description does not mention the parent table or column, fire the rule.

**Firing rule:** fire once per child column, not once per consuming object.
Example: `Encounters.PatientID` used in 50 joins but missing parent mention → fires **once**.

---

### §5.2 Architectural standards

#### §5.2.1 Layer per database — Critical

Each medallion layer must be implemented in its own database. A single database must not span
multiple layers.

**Detection:** use the layer assignments from `evaluation-config.json`. Flag any database
classified as `Mixed`.

---

#### §5.2.1.5 Medallion layer model — extended for NHS contexts — Must Have

Layer types recognised by the standards:

| Layer | Definition |
|---|---|
| Bronze | Raw / staging data, lightly typed, schema-flexible. |
| Silver (internal) | Cleansed, conformed, business-rule-applied for internal Trust consumption. |
| Submission Silver | Silver prepared to schema-match a national submission specification. Consumer is the national combination process, not Trust-internal reporting. |
| Gold (internal) | Trust-owned reporting layer, single source of truth for internal reporting. |
| Gold (external) | National-level reporting layer outside the Trust's control. |

Submission Silver is *both* Silver to the Trust *and* Silver to the national process.
Even though it is an output of the Trust, it is not Gold — the national combination makes it Gold.

---

#### §5.2.2 Layer transitions — Critical / Major

Data flows Bronze → Silver → Gold, adjacent layers only.

| Pattern | Severity |
|---|---|
| Skipping layers (e.g. Gold reads from Bronze) | **Critical** |
| Upward reads (e.g. Silver reads from Gold) | **Major** |
| External reads into Bronze | Permitted |
| External reads into Silver or Gold | **Major** (data should arrive via Bronze) |

Upward reads are Major (not Critical) in acknowledgement that they sometimes appear during
refactoring/migration. Not permitted as a permanent pattern.

**Detection:** use layer assignments from `evaluation-config.json` to classify cross-database
references discovered in Phase 2 orientation.

---

#### §5.2.2.5 Submission Silver should feed internal Gold — Warning (Guiding Principle)

Where a Trust prepares a Submission Silver dataset, the same dataset should ideally feed (or
be referenced by) the Trust's internal Gold layer.

Anti-pattern: a metric calculated once for Submission Silver (sent externally) and again
independently in internal Gold — a §7.2 D2 violation waiting to happen.

**Detection:** flag where the same metric name or calculation pattern appears independently in
both Submission Silver and internal Gold without a shared source.

---

#### §5.2.3 No silent data correction — Critical (a) / Major (b)

Data quality issues must be recorded as flags, never silently corrected. All records with DQ
issues must remain available for viewing and filtering in the reporting layer.

DQ flag location (in order of preference):
1. Preferred: a dedicated DQ database with referential integrity back to Bronze/Silver
2. Acceptable fallback: flag columns within the warehouse tables themselves

There must be only **one** authoritative source of flagging for any particular DQ measure.

| Sub-rule | Severity |
|---|---|
| (a) Silent correction of data inside the warehouse | **Critical** |
| (b) Multiple authoritative sources of flagging for the same DQ measure | **Major** |

**Detection (a):** look for `UPDATE` statements in Silver/Gold that overwrite source-system
values without writing a flag column.
**Detection (b):** identify DQ flag columns for the same concept across multiple tables/databases.

---

#### §5.2.4 Constraints by layer — multiple severities

| Layer | Constraint requirements |
|---|---|
| Bronze | None. Maximise landing success. |
| Silver and Gold | Unique constraints and check constraints required where they preserve referential integrity. |

| Sub-rule | Severity |
|---|---|
| (a) Silver/Gold table missing required unique or check constraints | **Minor** |
| (b) Foreign key constraint present | **Warning** |
| (c) Table missing primary key with no acceptable alternative or justification | **Critical** |

Acceptable alternatives to a primary key (do not trigger 5.2.4(c)):
- Unique constraint or unique index enforced on a logical key
- Clustered columnstore index
- Documented justification in extended properties or header comment, where:
  - Performance/space on very large tables, with integrity managed by the build process
  - Source data with valid duplicates — table must still carry a unique row identifier (GUID or IDENTITY)

---

#### §5.2.5 Gold measures abstraction table — Critical

The Gold layer must contain a measures abstraction table that tracks the definitions of all
metrics exposed to reporting, including any variants.

Variant measures must use a shared root and descriptive suffix:
e.g. `ED4hrWaitTime_All`, `ED4hrWaitTime_Type1-2`.

In Silver: variants documented in code comments.
In Gold: variants tabulated in the measures abstraction table.

**Detection:** check for a measures abstraction table in each Gold database. Report if absent.

---

### §5.3 Behavioural standards

#### §5.3.1 Atomic update pattern — Major

Procedures updating reporting datasets must:
- Build in `_work` tables
- Swap atomically inside `BEGIN TRANSACTION ... TRY COMMIT / CATCH ROLLBACK`
- Swap implemented via `DROP`/`sp_rename`, or `TRUNCATE`/`DELETE`/`INSERT`

Benefits: maximises data availability, eliminates dirty reads on warehouse-internal tables,
allows rollback to consistent state.

Non-reporting or non-updateable procedures (config refreshes, lookups, scratch) are exempt.

**Detection:** flag reporting-table update procedures that lack `_work` table creation and
atomic swap pattern.

---

#### §5.3.2 Dirty reads — Major

`WITH (NOLOCK)` and `SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED` must not be used when
reading warehouse-internal tables. The atomic swap pattern (§5.3.1) eliminates the need.

Permitted when reading from external/linked-server sources (must be commented with justification).

Temporary mitigation exemption: if a dirty read is a temporary mitigation, the comment must
explicitly state this (e.g. `-- Temp mitigation: locking investigation underway, see ticket XYZ`).
Flag but treat as expected when explicit mitigation comment is present.

**Detection (semantic — not pure pattern-matching):**
1. Track source-system-instance mapping from `evaluation-config.json`.
2. For each dirty-read occurrence, identify the source object.
3. If warehouse-internal → flag Major.
4. If external/linked-server → check for justifying comment; downgrade to Minor if absent.

Note: purely mechanical `WITH (NOLOCK)` flagging produces false positives in multi-server estates.
Defer this rule rather than over-flag on first-pass builds where semantic resolution is incomplete.

---

#### §5.3.3 Build pattern: insert then update — Critical

Datasets must be built using an initial `INSERT` followed by `UPDATE` statements on the same table.
Deeply nested CTEs, nested views, and nested subqueries must be avoided.

The initial INSERT must preserve the primary key of the "driving table".

Exception: windowed functions used to update a table (e.g. populating `Ix`/`RevIx` via
`ROW_NUMBER()`) may use a subquery or CTE.

**Severity rationale:** Critical not because the code breaks, but because deeply nested logic
creates a single-point-of-failure risk — only the original author can confidently change it.

**Detection:** flag procedures where the primary dataset build is driven by a multi-level CTE,
nested subquery chain, or nested view reference rather than insert-then-update.

---

#### §5.3.4 Repeated subqueries — Minor

If a subquery is used multiple times within a procedure, it must be materialised into a
temporary table or table variable.

**Detection:** identify duplicate or near-duplicate subquery patterns within a single procedure.

---

#### §5.3.5 Configuration over CASE — Warning (Guiding Principle)

Differential behaviour in stored procedures should be managed via database configuration tables,
not via CASE statements or scalar functions.

Tables preferred over functions: tables can be exposed to end users and altered through a UI
without code changes.

**Detection:** flag CASE statements driving business logic (distinct from CASE used for simple
data transformation); suggest table-driven config as the refactor.

---

#### §5.3.6 Dynamic SQL — Guiding Principle (no severity)

Dynamic SQL is permitted as a refactoring mechanism for predictable code variations, provided:
- Sufficient inline documentation explains how the dynamic SQL works
- Easy options exist to expose the generated SQL for debugging (e.g. `@DebugOnly` parameter)

Positive principle — does not contribute to the violation score.

---

### §5.4 Procedure structure standards

#### §5.4.1 One procedure, one purpose — Major

Default: one procedure, one purpose. Refactoring to remove duplication takes precedence.

| What varies between outputs | Standard |
|---|---|
| Output schema differs | Split into separate procedures. Narrower calls wider via `INSERT INTO #temp EXEC uspDetail`. Names share a recognisable root. |
| Output schema identical, only filtering differs | Single procedure with `@OutputType` (or equivalent) parameter. |

**Detection:** flag procedures that appear to serve multiple unrelated output schemas without
a clear shared-root naming pattern indicating intentional decomposition.

---

## §6 Standards — Reports

*Placeholder. Detailed standards to be drafted in a subsequent phase.*

Areas to be covered: tool selection, data sourcing rules, required report objects,
UX standards, tool-specific rules (Tableau, SSRS, Excel).

---

## §7 Refactoring signals

Refactoring is a first-class, mandatory area of the standards.
Organising principle: **change once, applies everywhere.**

### §7.1 Output shape

Reported as patterns across the codebase, not per-object findings.
Each signal contains: pattern description, list of all objects with file:line citations,
recommended refactor, estimated impact/priority.

A pattern in 47 objects is reported once with 47 citations — but each object carries the
signal's severity in its worst-finding record for scoring.

### §7.2 Signal types and severities

#### Type A — Repeated logic

| ID | Pattern | Recommendation | Severity |
|---|---|---|---|
| A1 | Same SQL fragment (or near-identical) across N procs/views | Extract to a function or shared proc | **Minor** |
| A2 | Same business calculation (age-from-DOB, financial year, etc.) in multiple places, possibly with subtle variations | Centralise; surface variations explicitly | **Major** |
| A3 | Same JOIN pattern repeated across procs | Persist the joined result once in Silver or Gold. Do not abstract into a view — views obscure code without benefit. | **Minor** |
| A4 | Same JOIN pattern repeated within a single proc | Materialise into a temporary table | **Minor** |

#### Type B — Misplaced logic (push upstream)

| ID | Pattern | Recommendation | Severity |
|---|---|---|---|
| B1 | Calculations in reports that should be in Gold | Move to Gold | **Critical** |
| B2 | Calculations in Gold that should be in Silver | Move to Silver | **Critical** |
| B3 | Lookups / joins repeated in Gold that should have been resolved in Silver | Resolve in Silver | **Major** |
| B4 | Filters or flagging in Gold that should have been done in Silver | Move to Silver | **Critical** |

**Severity rationale for B1, B2, B4 (Critical):** downstream duplication of calculations,
filters, and flags is a primary cause of single-version-of-the-truth violations.
Once the pattern spreads, reconciling divergent definitions becomes prohibitively expensive.
Analogy: invasive plant — cheap to remove when caught early, effectively unkillable once spread.

**B3** is Major (not Critical) because repeated Gold lookups erode efficiency without actively
misrepresenting meaning.

#### Type C — Anti-patterns (refactor in place)

| ID | Pattern | Recommendation | Severity |
|---|---|---|---|
| C1 | Deeply nested CTEs / subqueries / nested views | Refactor to insert-then-update on a temp table (§5.3.3) | **Critical** |
| C2 | CASE statement chains driving business logic | Refactor to table-driven config (§5.3.5) | **Critical** |
| C3 | Hard-coded source database names (3-part / 4-part naming) | Abstract via replica abstraction views (§5.1.9) | **Major** |

**C2 severity rationale:** CASE chains are a common source of single-version-of-the-truth
violations — same family of risk as Type B. Every CASE chain duplicated across procs is a
divergent business definition waiting to happen.

#### Type D — Structural drift

| ID | Pattern | Recommendation | Severity |
|---|---|---|---|
| D1 | Multiple objects representing the "same thing" with slight differences | Consolidate to a single object; document any variants explicitly | **Major** |
| D2 | Multiple measure definitions for the same metric across reports | Variants permitted but must be explicit: code comments in Silver, measures abstraction table in Gold (§5.2.5), shared root + descriptive suffix naming | **Critical** |

### §7.3 Triage and grouping

**Stage 1 — Scoring (reliable):** every signal scored by impact: objects affected × estimated
complexity × severity. Output sorted by impact.

**Stage 2 — Mechanical grouping (reliable):** exact and near-exact duplicates grouped automatically.

**Stage 3 — Semantic grouping (best-effort, deferred):** thematic grouping not implemented in
first version. Will be considered in a later release once real-world signal volume is understood.

### §7.4 "Looks bad but is actually fine" section

The skill must produce this section. It lists patterns considered for flagging that were dismissed,
with reasoning. **This section is mandatory.** An empty section means the evaluation did not
look hard enough.

---

## §12 Severity tiers and scoring

### §12.1 Severity tier definitions

| Tier | Meaning |
|---|---|
| **Critical** | Violates a core architectural principle, or contains a pattern known to cause severe long-term damage (single-version-of-the-truth erosion, single-point-of-failure code accessibility risk). |
| **Major** | Violates an important standard with real consequences but recoverable damage. |
| **Minor** | Style and consistency issues that don't break correctness or maintainability. |
| **Warning** | Permitted but flagged for awareness, or aspirational rules (Guiding Principles). |
| **Must Have** | Positive structural rules — absence is a finding, but they are not violation-tier rules. |

### §12.2 Object classification (worst-finding)

| Classification | Condition |
|---|---|
| Critical | 1+ Critical findings |
| Major | 0 Critical, 1+ Major findings |
| Minor | 0 Critical/Major, 1+ Minor findings |
| Warning | 0 Critical/Major/Minor, 1+ Warnings |
| Clean | No findings |

Every object counts equally. No weighting by object type or size.

### §12.3 Executive summary view (board-level)

One number per classification, summing to 100%:

> **Codebase compliance, as of [date]**
> - Clean — 42%
> - Warning — 18%
> - Minor — 21%
> - Major — 14%
> - Critical — 5%
> *Trend vs last quarter: Clean +3%, Critical −2%*

### §12.4 Developer-facing breakdown

Same percentages, split by domain:
Structural / Architectural / Behavioural / Procedure Structure / Reports / Refactoring

### §12.5 Guiding Principles adherence

Reported separately as adherence percentages alongside the main score.
Guiding Principles also contribute to the main score (typically as Warnings).

### §12.6 Severity index (55 rules total)

**Critical (12):** §5.2.1, §5.2.2 (skipping layers), §5.2.3(a), §5.2.4(c), §5.2.5, §5.3.3,
§7.2 B1, B2, B4, C1, C2, D2

**Major (19):** §5.1.1(a), §5.1.5, §5.1.7, §5.1.9, §5.1.10b, §5.1.13, §5.1.15(a), §5.1.16,
§5.1.18, §5.2.2 (upward reads), §5.2.2 (external reads bypassing Bronze), §5.2.3(b), §5.3.1,
§5.3.2, §5.4.1, §7.2 A2, B3, C3, D1

**Minor (8):** §5.1.1(b), §5.1.10c, §5.1.17, §5.2.4(a), §5.3.4, §7.2 A1, A3, A4

**Warning (10):** §5.1.6, §5.1.8, §5.1.10a, §5.1.11, §5.1.14, §5.1.15(b), §5.1.15(c),
§5.2.2.5, §5.2.4(b), §5.3.5

**Must Have (6 — positive structural rules, no severity):** §5.1.2, §5.1.3, §5.1.4, §5.1.12,
§5.2.1.5, §5.3.6

### §12.7 Note on Clean classification

Universal Warning-tier rules (notably §5.1.8 — square brackets) mean Clean classification is
rarely achievable in real codebases. This is a feature, not a flaw.

The realistic interpretation of Clean is "an object actively reviewed and brought up to current
standards." Under high-bar standards, expect Clean rates of 0–10% in mature codebases.
The Warning tier is the practical *target* for most codebases, not Clean.
