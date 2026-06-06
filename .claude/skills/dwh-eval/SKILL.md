---
name: dwh-eval
description: Evaluates a SQL Server data warehouse environment against defined architectural, structural, and behavioural standards. Surfaces technical debt, refactoring opportunities, and standards compliance as a persistent, committable report. Use when asked to evaluate a data warehouse, assess technical debt, run a DWH evaluation, audit warehouse standards, or check warehouse compliance.
disable-model-invocation: true
shell: powershell
---

# Data Warehouse & Reporting Standards Evaluator

This skill evaluates a SQL Server data warehouse estate against the standards defined in
[standards/dw-standards.md](standards/dw-standards.md).

It produces a persistent `EVALUATION_REPORT.md` at the root of the evaluated environment
that can be committed, tracked over time, and used to drive remediation work.

---

## Phase 0 — Check for existing configuration

Look for `evaluation-config.json` at the root of the environment being evaluated.

- **Found** → skip to Phase 2 (Orientation).
- **Not found** → proceed to Phase 1 (Setup).

---

## Phase 1 — Interactive setup (first run only)

Walk the user through the following prompts. Persist all answers to `evaluation-config.json`
using the schema in [templates/evaluation-config.schema.json](templates/evaluation-config.schema.json).

### 1.1 Environment-level questions

1. What is the name of this environment? (used as the report header)
2. Is the warehouse hosted on a single server, or split across multiple servers?
3. Which report file types are present? (Tableau `.twb`/`.twbx` / SSRS `.rdl` / Excel `.xlsx` / other)
4. Are there any folders that should be classified differently from the file-extension defaults?

### 1.2 Per-database questions (repeat for each folder under `warehouse/`)

For each database directory discovered:

1. Which server hosts this database? *(skip if single-server)*
2. Which medallion layer does this database represent?
   Options: `Bronze` / `Silver (internal)` / `Submission Silver` / `Gold (internal)` / `Unknown` / `Mixed — flag for review`
3. Is this a warehouse database, reporting layer, DQ database, or something else?

### 1.3 SQLFluff check

Check whether SQLFluff is available:

```powershell
sqlfluff --version
```

- **Available** → note the version; formatting checks will run.
- **Not available** → check whether `pip` is available:
  ```powershell
  pip --version
  ```
  - **pip available** → offer to install: *"SQLFluff is not installed. I can install it now with `pip install sqlfluff`. Shall I go ahead?"*
    - If yes → run `pip install sqlfluff`, then add the Scripts directory to the user PATH if needed, then verify with `sqlfluff --version`. Record `sqlfluff_available: true` in config.
    - If no → record `sqlfluff_available: false` in config and note in report: *"Formatting checks (casing, whitespace, indentation consistency) were not run because SQLFluff was not installed."*
  - **pip not available** → record `sqlfluff_available: false` in config and note in report as above. Suggest: *"To enable formatting checks in a future run, install Python and run `pip install sqlfluff`."*

---

## Phase 2 — Orientation (always runs before evaluation)

Before forming any evaluation opinions, build a mental model of the environment.
Record findings in the **Mental Model** section of the report.

Steps:

1. **Map the directory structure** — list all databases, their layer assignments, and file counts.
2. **Inventory objects** — count tables, views, stored procedures, functions per database.
3. **Identify cross-database references** — scan for three-part (`db.schema.obj`) and four-part (`[server].db.schema.obj`) names.
4. **Identify replica abstraction layer** — look for schemas/views prefixed `vw_` in a dedicated abstraction schema.
5. **Identify source-system configuration** — look for `SrcSysID` / `SrcSysTypeID` patterns.
6. **Detect architectural-level patterns** — before per-object scoring, identify estate-wide issues:
   - Multiple parallel warehouse architectures in active use
   - Mixed-layer databases (one database hosting multiple medallion layers)
   - No structured DQ flagging system in evidence
   - Submission Silver / internal Gold divergence (same metric calculated twice)
   - Replica abstraction layer absent or partial
7. **Load the standards** — read [standards/dw-standards.md](standards/dw-standards.md) in full before proceeding.

---

## Phase 3 — Evaluation

Apply every rule in [standards/dw-standards.md](standards/dw-standards.md) to the environment.

### Core principles to follow throughout

- **File:line citation on every finding.** No finding is valid without a specific file path and line number.
- **Refactoring signals are reported as patterns, not per-object findings.** A pattern appearing in 47 objects is reported once with 47 citations — but each of those 47 objects carries the signal's severity in its worst-finding record for scoring.
- **Acknowledged deviations** (from `evaluation-config.json`) are respected — do not report them as violations. List them in the Acknowledged Deviations section of the report instead.
- **Run SQLFluff** (if available) against the warehouse SQL files and incorporate findings.

### Evaluation order

1. Structural standards (§5.1)
2. Architectural standards (§5.2)
3. Behavioural standards (§5.3)
4. Procedure structure standards (§5.4)
5. Reports (§6 — placeholder; skip if standards not yet defined)
6. Refactoring signals (§7)

---

## Phase 4 — Scoring

Score every object using the worst-finding classification from [standards/dw-standards.md](standards/dw-standards.md) §12:

| Classification | Condition |
|---|---|
| Critical | 1+ Critical findings |
| Major | 0 Critical, 1+ Major |
| Minor | 0 Critical/Major, 1+ Minor |
| Warning | 0 Critical/Major/Minor, 1+ Warnings |
| Clean | No findings |

Produce:
- Object counts and percentages per classification (total, and split by domain)
- Guiding Principles adherence percentages (separate from the main score)
- Top 5–10 items by impact score (objects affected × estimated complexity × severity)
- Quick wins (low-effort, high-value fixes)

---

## Phase 5 — Write report

Write `EVALUATION_REPORT.md` to the root of the evaluated environment.

### Report structure

1. **Executive summary** — score (%), finding counts by severity, largest debt concentrations, trend vs last run (if a prior report exists)
2. **Mental model** — the skill's understanding of the environment after orientation
3. **Architectural-level findings** — estate-wide patterns that amplify per-object findings
4. **Findings by area** — Structural / Architectural / Behavioural / Procedure Structure / Reports / Refactoring Signals
5. **Domain breakdown** — score split by domain
6. **Guiding Principles adherence**
7. **Top priorities** — top 5–10 by impact
8. **Quick wins**
9. **Looks bad but is actually fine** — patterns considered and dismissed *(this section is mandatory; an empty section means the evaluation did not look hard enough)*
10. **Acknowledged deviations**
11. **Open questions for the maintainer**

### Repeat-run behaviour

If a prior `EVALUATION_REPORT.md` exists:
- Mark resolved findings **RESOLVED** with the run date
- Tag new findings **NEW**
- Carry forward persistent findings unchanged
- Update the trend line in the executive summary

---

## Phase 6 — Feedback prompt

After writing the report, prompt the user:

1. Were any of the refactoring signal groupings wrong? (split / merge / rename)
2. Were any findings missed?
3. Were any findings false positives?

Record structured responses (grouping decisions, false-positive flags, severity overrides) in:
- `evaluation-feedback.json` in the environment repo *(environment-specific feedback)*
- `skill-feedback.json` in this skill repo *(skill-level feedback, accumulates across environments)*

Free-text context and rationale goes alongside the structured fields.
Skill-level feedback informs future runs; it does not override the skill's logic.
