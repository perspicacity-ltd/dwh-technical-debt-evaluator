---
name: dwh-eval
description: Evaluates a SQL Server data warehouse environment against defined architectural, structural, and behavioural standards. Surfaces technical debt, refactoring opportunities, and standards compliance as a persistent, committable report. Use when asked to evaluate a data warehouse, assess technical debt, run a DWH evaluation, audit warehouse standards, or check warehouse compliance.
disable-model-invocation: true
shell: powershell
allowed-tools: Read, Write, Glob, Grep, Bash(grep *), Bash(find *), Bash(head *), Bash(wc *), Bash(sqlfluff *), PowerShell(Get-ChildItem *), PowerShell(Get-Content *), PowerShell(Select-String *), PowerShell(New-Item *), PowerShell(Copy-Item *), PowerShell(Move-Item *), PowerShell(sqlfluff *)
---

# Data Warehouse & Reporting Standards Evaluator

This skill evaluates a SQL Server data warehouse estate against the standards defined in
[standards/dw-standards.md](standards/dw-standards.md).

It produces a persistent `EVALUATION_REPORT.md` at the root of the evaluated environment
that can be committed, tracked over time, and used to drive remediation work.

---

## Pre-flight — Model recommendation (runs first)

This evaluation depends heavily on nuanced semantic judgement: classifying layer
transitions, distinguishing warehouse-internal dirty reads from permitted external
ones (§5.3.2), grouping refactoring signals (§7.3), and populating the mandatory
"Looks bad but is actually fine" section (§7.4). These benefit materially from the
most capable model tier.

Before anything else, identify the model you are currently running as, and record it —
it must appear in the report output (see Phase 5).

- **If running on the most capable tier (Opus) at its latest version** → note this
  briefly (one line) and proceed straight to Phase 0. Do not interrupt the user.

- **If running on a lower tier (Sonnet, Haiku) or an older version → STOP. Do not
  proceed.** Ask the user whether they want to switch, and wait for their answer
  before doing anything else. Use `AskUserQuestion` (or an explicit blocking prompt)
  with this message:

  > *"⚠️ This skill performs best on the most capable model tier (Opus) at its latest
  > version — the evaluation involves substantial semantic judgement that weaker
  > models handle less reliably. You are currently running on **\<model\>**.*
  >
  > *This is a recommendation, not a requirement: more capable models consume tokens
  > faster, so if cost is a concern the current model will still produce a valid
  > evaluation — just with potentially less nuanced judgement.*
  >
  > *Would you like to switch to a more capable model before continuing?"*

  Offer two choices:
  - **Switch** → instruct the user to run `/model opus` (the skill cannot change the
    model itself), then continue. The next turn will be handled by the new model.
    Re-run this pre-flight check to confirm the upgrade took effect.
  - **Proceed on current model** → continue, but the report **must** carry the
    suboptimal-model warning (see Phase 5). Record that a suboptimal model was used.

**Do not force a model.** This skill deliberately does not set the `model:` frontmatter
field, because that would override the user's choice and impose the higher token cost
unconditionally. The check above is a hard stop-and-ask, but the user's decision to
proceed on a lower tier is always respected.

---

## Timing instrumentation (runs throughout)

Capture wall-clock timing per phase so the report can answer "how long will a re-run take?".

- At the very start of the run (pre-flight), record epoch seconds and keep it:
  - bash: `date +%s`
  - PowerShell: `[int](Get-Date -UFormat %s)`
- At each phase boundary, record another timestamp and compute the delta from the previous one. Maintain a simple `phase -> seconds` log (a scratch file under the OS temp dir is fine).
- Wall-clock per phase includes both tool execution and reasoning between calls — that is the real elapsed time the user experiences, which is what they want to know.
- The heaviest component is almost always the **per-object mechanical scan over the largest database**; call this out so the user knows where re-run time goes and what to scope down for a faster partial run.

Render the result in the **Run Timing** section of the report (Phase 5) and put a `Run duration` line in the report header.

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

### 1.4 Write environment permissions file

Write `.claude/settings.json` to the environment root. This grants Claude Code
path-scoped Read and Write access to the environment directory for all future runs,
so the user is not prompted for file access permissions when re-running the skill.

```json
{
  "permissions": {
    "allow": [
      "Read(<environment-root>/**)",
      "Write(<environment-root>/**)"
    ]
  }
}
```

Replace `<environment-root>` with the absolute path passed as `$ARGUMENTS`.

If `.claude/settings.json` already exists at the environment root, check whether
the Read and Write allow rules for the environment path are already present.
If they are, skip this step. If they are not, add the two rules to the existing
`permissions.allow` array rather than overwriting the file.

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
- **Counting is not adjudicating — the Type B / C2 rules require a semantic pass.** The refactoring rules that depend on *meaning* — §7.2 B1/B2/B4 (misplaced calculations, filters, flags), §7.2 A2 (repeated business calculation), §7.2 C2 (CASE driving business logic) — **cannot be evaluated by counting occurrences.** A raw count of `CASE` or `DATEDIFF` is a starting signal, not a finding. For each of these rules you must:
  1. **Read** the candidate statements (e.g. the actual CASE expressions, the actual calculations).
  2. **Judge** which encode genuine business logic / belong in a different layer (e.g. a hardcoded `Mins > 240` A&E breach threshold in Gold belongs in a measure definition; a length-of-stay `DATEDIFF` repeated across 40 Gold procs is a misplaced + repeated calculation), versus benign presentation logic (null handling, label mapping).
  3. **Cite** the located instances with file:line.
  - If, for any reason (volume, time, no reporting layer exposed for B1), a rule is only counted and not adjudicated, it **must be explicitly marked in the report as "counted, not adjudicated"** — never reported as clean. A quiet refactoring section that was only counted is a false negative, and false negatives on Type B/C2 are exactly the single-version-of-the-truth failures the standards exist to prevent.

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

### Model disclosure (required in every report)

The report header metadata **must** include the model used for the run and the total run duration:

```
**Model used:** <model name and version, e.g. Opus 4.8 / Sonnet 4.6>
**Run duration:** <total wall-clock, e.g. 7m 40s> (see Run Timing section)
```

**If a suboptimal model was used** (the user chose to proceed on a lower tier at the
pre-flight stop), emit this warning block immediately after the report title, before
the Executive Summary. It combines a GitHub-style alert (renders red-accented on
GitHub) with an inline-styled HTML block (renders large red text in VS Code preview
and other style-honouring renderers):

```html
> [!CAUTION]
> **SUBOPTIMAL MODEL USED — see warning below.**

<div style="color:#cc0000; font-size:20px; font-weight:bold; border:3px solid #cc0000; padding:14px; margin:14px 0;">
⚠️ WARNING — SUBOPTIMAL MODEL USED<br><br>
This evaluation was produced using <b>&lt;model&gt;</b>, which is below the recommended
tier for this skill. Semantic judgements — layer-transition classification, dirty-read
analysis (§5.3.2), refactoring-signal grouping (§7.3), and the "looks bad but is
actually fine" assessment (§7.4) — may be less reliable than an evaluation run on the
most capable model tier.<br><br>
Recommendation: re-run with <code>/model opus</code> for higher confidence in these findings.
</div>
```

Replace `<model>` with the actual model name. If an optimal model (Opus, latest version)
was used, omit the warning block entirely and simply record the model in the header.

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
12. **Run timing** — per-phase wall-clock breakdown (see below)

### Run timing section (required)

Render the timing log captured during the run as a table, so the reader can judge re-run cost:

| Phase / component | Wall-clock |
|---|---|
| Setup / config (0–1) | … |
| Orientation — inventory + cross-reference scan (2) | … |
| Evaluation — mechanical rule scans (3) | … |
| Evaluation — semantic adjudication of Type B/C2 (3) | … |
| Scoring + report/CSV/object-output writing (4–5) | … |
| **Total** | … |

Add a one-line note identifying the slowest component (typically the per-object scan over the largest database) and, if useful, an estimate for a scoped partial re-run (e.g. "single database: ~X").

### 5.2 — Also write FINDINGS.csv

After writing `EVALUATION_REPORT.md`, write `FINDINGS.csv` to the same root directory.

The CSV is the team handoff artifact — one row per discrete finding, designed to be filtered, assigned, and tracked in a spreadsheet or task tool.

**Columns:**

| Column | Content |
|---|---|
| `Server` | Server name from evaluation-config.json |
| `Database` | Database name |
| `Layer` | Layer from evaluation-config.json |
| `Schema` | Schema name of the affected object |
| `Object` | Object name |
| `Object_Type` | `Table` / `View` / `Stored Procedure` / `Function` / `Database` / `Estate` |
| `Rule` | Rule reference (e.g. `§5.1.1(a)`) |
| `Severity` | `Critical` / `Major` / `Minor` / `Warning` |
| `Finding` | One-sentence description of the specific violation |
| `Action_Required` | Concrete remediation step for the team |
| `File_Path` | Relative path from environment root (blank for estate-level findings) |
| `Line_Number` | Line number of the violation (blank where not applicable) |
| `Notes` | Any additional context, caveats, or cross-references |

**Rules for populating the CSV:**

- Every finding in `EVALUATION_REPORT.md` must have at least one corresponding row in the CSV.
- For findings that affect many objects (e.g. §5.1.16 — no MS_Description), emit one row per *database* rather than one row per object, noting the estimated scope in `Notes`. The team can break these down further during remediation.
- For architectural-level findings (AF-1 through AF-n), set `Object_Type` to `Database` or `Estate` and leave `Schema` / `Object` blank.
- Refactoring signals are one row per signal (not per affected object), with all affected file paths listed in `Notes` (pipe-separated if long).
- On repeat runs, carry forward unresolved rows and add a `Status` column with values `Open` / `Resolved` / `New`.

### 5.3 — Also write OBJECTS.csv (object-level output, every run)

After `FINDINGS.csv`, write `OBJECTS.csv` to the same root directory. Where `FINDINGS.csv`
is one row per *finding*, `OBJECTS.csv` is **one row per object in the estate** with its
worst-finding classification — the per-object inventory that drives the §12 scoring and lets
a team see the status of every individual object.

**One row for every table, view, stored procedure, and function discovered** (not just those
with findings — Clean objects appear too).

**Columns:**

| Column | Content |
|---|---|
| `Server` | Server name |
| `Database` | Database name |
| `Layer` | Layer from evaluation-config.json |
| `Schema` | Schema name |
| `Object` | Object name |
| `Object_Type` | `Table` / `View` / `Stored Procedure` / `Function` |
| `Classification` | Worst-finding tier: `Critical` / `Major` / `Minor` / `Warning` / `Clean` (§12.2) |
| `Worst_Rule` | The rule reference driving the classification (blank if Clean) |
| `Finding_Count` | Number of distinct findings against this object |
| `Rules_Hit` | Pipe-separated list of all rule references hit (blank if Clean) |
| `File_Path` | Relative path from environment root |
| `Status` | On repeat runs: `Open` / `Resolved` / `New` / `Improved` / `Regressed` |

This file is the authoritative source for the §12.3 executive-summary percentages — they are
computed by counting `Classification` across all rows.

### Repeat-run behaviour

If a prior `EVALUATION_REPORT.md` exists:
- Mark resolved findings **RESOLVED** with the run date
- Tag new findings **NEW**
- Carry forward persistent findings unchanged
- Update the trend line in the executive summary

If a prior `FINDINGS.csv` exists:
- Carry forward all rows, adding `Status` column (`Open` / `Resolved` / `New`)
- Mark rows for findings no longer present as `Resolved` with the run date in `Notes`
- Add new rows tagged `New`

If a prior `OBJECTS.csv` exists:
- Compare each object's `Classification` to the prior run
- `Status` = `Improved` (moved to a less severe tier), `Regressed` (more severe),
  `New` (object added since last run), `Resolved` (now Clean), or `Open` (unchanged)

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
