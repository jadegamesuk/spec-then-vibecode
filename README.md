# Spec Then Vibecode

![License](https://img.shields.io/github/license/jadegamesuk/spec-then-vibecode)
![Status](https://img.shields.io/badge/status-active-success)
![Methodology](https://img.shields.io/badge/development-spec--driven-blue)
![AI](https://img.shields.io/badge/AI-agentic%20workflow-purple)

Build software by writing the specification first and generating code second.

Spec Then Vibecode is a specification-driven workflow that treats AI as an implementation tool rather than a product designer. The goal is to reduce hallucinations, prevent scope creep, and ensure generated code matches documented requirements.

## Workflow

```text
[spec-grill] (optional)
      ↓
[spec-writer] (optional) → spec.md
      ↓
  scope-audit
      ↓
   spec-audit
      ↓
  task-planner
      ↓
test-spec-generator
      ↓
  coding-agent
      ↓
     tester
      ↓
compliance-auditor
```

## Core Principles

- Specification before implementation
- Requirements before code
- Tests before validation
- No undocumented functionality
- No AI product decisions
- No inferred requirements

## Specification Format

Create a `spec.md` containing:

```text
Goal
In Scope
Out of Scope
User Workflow
Requirements
Frontend
Backend
Database
Storage
Project Constraints
Authentication
Acceptance Criteria
Required External Dependencies
Verification
Finish Condition
```

## Repository Structure

```text
docs/
└── full-methodology.md

skills/
├── spec-grill.md
├── spec-writer.md
├── scope-audit.md
├── spec-audit.md
├── task-planner.md
├── test-spec-generator.md
└── compliance-auditor.md

agents/
├── coding.md
└── tester.md

quickstart.md
spec-template.md
```

## Process

### Spec Grilling (Optional)

Interviews the user round by round with concrete options and trade-offs to surface blind spots, edge cases, and non-goals before `spec.md` is written.

### Spec Writing (Optional)

Synthesizes settled decisions from `spec-grill` into `spec.md` using `spec-template.md` without inventing unconfirmed requirements.

### Scope Audit

Validates that the proposed solution is appropriately scoped, internally consistent, and realistically capable of achieving the stated goal without overengineering or missing critical assumptions.

### Specification Audit

Validates that the specification can be implemented and verified exactly as written and identifies missing requirements, ambiguities, contradictions, undefined behaviour, and edge cases.

### Task Planning

Converts the approved specification into ordered, independently completable implementation tasks in `tasks.md`.

### Test Specification Generation

Creates tests derived from requirements and acceptance criteria in `test-spec.md`.

### Coding

Implements all tasks from `spec.md`, `tasks.md`, and `test-spec.md` without inferring requirements or adding unrequested functionality.

If information is missing or implementation cannot continue:

```text
Specification clarification required.
```

### Testing

Executes the tests defined in `test-spec.md` against the generated code without inventing extra tests or redefining expected behaviour.

### Compliance Audit

Verifies:

- Every requirement, acceptance criterion, and task is implemented
- Every test exists and passes
- No undocumented functionality or contradictory behaviour exists
- Technologies, project constraints, and required external dependencies are respected

## Limitations

This workflow can only validate information explicitly written in the specification. Missing or incorrect requirements in `spec.md` will result in missing or incorrect behaviour in the final application.

## Detailed Documentation

See `quickstart.md`, `docs/full-methodology.md`, and the individual files under `skills/` and `agents/` for step-by-step instructions and full prompt definitions.
