### Spec-Driven Vibe Coding Steps

Given my goal to complete projects reliably using AI, it works best to document what I want rigorously first and have the LLM implement it exactly. Rather than vibe coding a solution from scratch, fully specifying the system upfront ensures I know the exact output I am getting.

The methodology follows these steps:

---

#### 1. Optional Discovery (`spec-grill` & `spec-writer`)

- **(Optional) `spec-grill`:** Before writing `spec.md`, an interactive agent uses `skills/spec-grill.md` to interview me round by round with concrete options and trade-offs across every section of `spec-template.md`. This surfaces blind spots, edge cases, and non-goals early until a shared understanding is reached (`GRILL COMPLETE`).
- **`spec-writer`:** When `spec-grill` is used, `skills/spec-writer.md` synthesizes the settled decisions into `spec.md` using `spec-template.md` without inventing unconfirmed requirements. If I already have a clear plan, I can skip directly to writing `spec.md` manually.

---

#### 2. Write `spec.md`

`spec.md` uses the exact top-level headings defined in `spec-template.md`:

- `# Goal`: Overarching target that explains what the software should do (e.g., translate a video uploaded by the user)
- `# In Scope`: Specific capabilities the software must contain to reach the goal (e.g., HTML5 web interface)
- `# Out of Scope`: Specific capabilities the software must NOT contain (e.g., public API, authentication, files over 1 GB, billing, admin dashboard)
- `# User Workflow`: Step-by-step path the end user clicks through to use the product (e.g., upload file, monitor progress, download translated file)
- `# Requirements`: Specific functional rules and limits the software must satisfy (e.g., minimal options, HTML5, CSS, explicit error handling, max 1 video upload at a time)
- `# Frontend`: Frontend stack or UI solution (e.g., React, Electron, vanilla HTML/CSS/JS)
- `# Backend`: Backend runtime or framework (e.g., Node.js, Python FastAPI)
- `# Database`: Database engine (e.g., PostgreSQL, SQLite, or `None`)
- `# Storage`: File or object storage mechanism (e.g., S3, local disk, or `None`)
- `# Project Constraints`: Operational, hardware, or environment limits (e.g., Ubuntu 24.04 only, offline, GPU-required, max RAM usage 8 GB, Docker Compose)
- `# Authentication`: How users authenticate to access the product (e.g., None, Google login, OAuth2, session cookies)
- `# Acceptance Criteria`: Objectively verifiable outcomes required for completion (e.g., user uploads valid file, user is informed upload succeeded, invalid file formats rejected with clear error, progress bar updates during processing)
- `# Required External Dependencies`: External APIs, models, or third-party services required (e.g., `None`)
- `# Verification`: Concrete proof-of-done checks beyond a passing build (e.g., exact test/CLI command and expected exit/output, a real runtime scenario, and one failure/edge case)
- `# Finish Condition`: Exact completion and stop rules for autonomous runs (e.g., halt when checks pass and diffs stay in scope; stop and ask instead of guessing on ambiguity, two identical verification failures, or out-of-scope edits)

---

#### 3. Scope Audit (`scope-audit`)

`spec.md` is handed to a read-only agent via `skills/scope-audit.md` to verify whether the proposed solution is appropriately scoped and capable of achieving the stated goal without overengineering or missing critical business, usage, scale, or operational assumptions.

- The agent must NOT fill in blanks, infer requirements, or make product decisions.
- Every issue must reference the relevant section, explain why it is a scope/feasibility issue, and state what assumption or boundary needs clarification.
- Issues are categorized by severity:
  - **High Severity:** Goal cannot be achieved with the defined scope; architecture or constraints make the solution infeasible; critical business, usage, scale, or operational assumption is missing.
  - **Medium Severity:** Scope boundary between In Scope and Out of Scope is unclear; important usage, operational, or scale assumption is undefined; architecture decision appears unjustified for the goal; included functionality does not clearly support the stated goal.
  - **Low Severity:** Clarity issue, style issue, or improvement suggestion.

Output format for `scope-audit`:

```text
PASS | FAIL

High Severity:
- ...

Medium Severity:
- ...

Low Severity:
- ...
```

I update `spec.md` to resolve all High and Medium severity findings and re-run `scope-audit` until it returns `PASS` (zero High or Medium severity issues remaining).

---

#### 4. Specification Audit (`spec-audit`)

`spec.md` is reviewed by a read-only agent via `skills/spec-audit.md` to determine whether the specification can be implemented and verified exactly as written without developer assumptions.

- The agent must NOT fill gaps, guess intent, add features, or make implementation decisions.
- Every issue must reference the relevant section, explain why implementation or verification would be blocked, and describe what clarification is needed.
- Issues are categorized by severity:
  - **High Severity:** Requirement cannot be implemented as written; direct contradiction exists between requirements or sections; critical system behaviour is unspecified; critical implementation detail is missing.
  - **Medium Severity:** Ambiguous behaviour that forces a developer assumption; edge case or error state undefined; acceptance criteria incomplete or not objectively verifiable; workflow step lacks a defined outcome.
  - **Low Severity:** Clarity issue, style issue, or improvement suggestion.

Output format for `spec-audit`:

```text
PASS | FAIL

High Severity:
- ...

Medium Severity:
- ...

Low Severity:
- ...
```

I update `spec.md` to resolve all High and Medium severity findings and re-run `spec-audit` until it returns `PASS` (zero High or Medium severity issues remaining).

---

#### 5. Task Planning (`task-planner`)

`spec.md` is read by an agent via `skills/task-planner.md`, which breaks all work from `spec.md` into ordered, independently completable implementation tasks with clear success criteria and writes them to `tasks.md`.

Output format for `task-planner`:

```text
tasks.md
```

---

#### 6. Test Specification Generation (`test-spec-generator`)

An agent reads both `spec.md` and `tasks.md` via `skills/test-spec-generator.md` and generates `test-spec.md`. Each test case maps directly to a requirement or acceptance criterion (with Test ID, Requirement, Preconditions, Action, and Expected Result) rather than implementation guesses.

Output format for `test-spec-generator`:

```text
test-spec.md
```

---

#### 7. Implementation (`agents/coding.md`)

A coding agent reads `spec.md`, `tasks.md`, and `test-spec.md` and implements every task in `tasks.md`.

- The coding agent may only use information contained in those three files.
- It must NOT infer requirements, add unrequested functionality, remove requirements, substitute technologies, or implement optional behaviour unless explicitly specified.
- If missing or ambiguous information blocks implementation, the coding agent must stop immediately, output `Specification clarification required.`, and list the missing information, related section, and why implementation is blocked.
- Once clarification is added to `spec.md`, the coding agent reviews previously generated code for impact, refactors if needed, and resumes implementation.

---

#### 8. Testing (`agents/tester.md`)

A testing agent reads `test-spec.md` and the generated source code, implements/executes the exact test cases defined in `test-spec.md` without inventing extra tests or redefining expected behaviour, and reports `PASS` or `FAIL` with per-test results.

---

#### 9. Compliance Audit (`compliance-auditor`)

A read-only agent runs `skills/compliance-auditor.md` to compare `spec.md`, `tasks.md`, `test-spec.md`, the generated source code, and the test results.

It verifies that:

- Every requirement is implemented
- Every acceptance criterion is implemented
- Every task is implemented
- Every test in `test-spec.md` exists and passes
- No undocumented functionality exists
- No contradictory behaviour or constraint/dependency violations exist

Output format for `compliance-auditor`:

```text
PASS | FAIL

Implemented but not specified:
- ...

Specified but not implemented:
- ...

Failed Acceptance Criteria:
- ...

Constraint Violations:
- ...

Dependency Violations:
- ...

Summary:
- Requirement Coverage
- Task Coverage
- Test Coverage

Overall Status:
PASS | FAIL
```

---

#### 10. Handling Specification Changes After Implementation Starts

If requirements change once coding has begun:

- Update spec.md (optionally running skills/spec-grill.md first for new trade-offs)
- Re-run skills/scope-audit.md until PASS
- Re-run skills/spec-audit.md until PASS
- Regenerate tasks.md via skills/task-planner.md
- Regenerate test-spec.md via skills/test-spec-generator.md
- Have the coding agent review existing code for impact, refactor as needed, and resume implementation
- Re-run agents/tester.md and skills/compliance-auditor.md
