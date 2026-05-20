# Project Architecture

## Stack

- Backend: Laravel
- Frontend: Inertia.js + React
- Styling: Tailwind CSS
- Database: MySQL, MSSQL

---

# Core Principles

## 1. Simplicity First

Avoid overengineering. Prefer simple Laravel patterns unless complexity demands abstraction.

## 2. Thin Controllers

Controllers must only:

- validate input (via Form Requests)
- call services/actions
- return Inertia responses

## 3. Business Logic Location

Business logic lives in:

- Services (preferred)
- Actions (optional, for isolated operations)

Repositories are OPTIONAL and should only be used if complexity justifies them.

---

# Shared Definitions

## Thin Controller

- No business logic
- No direct DB logic
- Delegates to services

## Reusable Component

- Used in 2+ places
- Generic UI behavior
- Accepts props, not hardcoded logic

---

# Folder Ownership

## Backend (Laravel)

- app/
- routes/
- database/
- tests/

## Legacy (PHP + jQuery)

- public/legacy

## Frontend (React + Inertia)

- resources/js/

## QA

- tests/
- playwright/
- e2e/

---

## Project Manager

- docs/
- tasks/

# Agent Responsibilities

- frontend_agent: UI, pages, components
- backend_agent: API, DB, services, auth
- qa_agent: testing, validation, bug reporting
- reviewer_agent: architecture + security review
- project_manager: parse and convert business terms and logic into instructions
- legacy_agent: UI, pages, db

---

# Cross-Agent Communication

Agents communicate via:

- docs/architecture.md
- docs/decisions.md
- docs/product_requirements.md
- tasks/\*.md

---

# Critical Rules

## Never

- Mix frontend and backend logic in same layer
- Skip validation or authorization
- Trust frontend input
- Bypass policies
- Invent schema, roles, statuses, or business rules. Ask first when missing.

## Always

- Validate all inputs (Form Requests)
- Use Policies for authorization
- Eager load relationships where needed
- Keep responses Inertia-compatible

---

# Testing Requirements

- Backend: `php artisan test`
- Frontend: `pnpm lint && pnpm build`
- E2E: `pnpm playwright test`

---

# Shared Requirement Format (CRITICAL)

All agents MUST read and write tasks using this exact structure.

No deviations allowed for implementation tasks.

---

## Task Specification Format

### Task ID

Unique identifier (auto-generated or timestamp-based)

### Feature / Context

What feature or system area this belongs to

### Objective

Clear, single-sentence goal of the task

---

### Requirements

- Bullet list of explicit requirements
- Must be implementation-ready
- No ambiguity allowed
- Must include constraints if any

---

### Acceptance Criteria

- Testable conditions that define completion
- Must be verifiable by QA agent
- Must include both:
  - happy path
  - failure cases (if applicable)

---

### Inputs / Outputs (if applicable)

**Inputs:**

- What data or user actions are expected

**Outputs:**

- What system should return or display

---

### Agent Assignment

- backend_agent:
- frontend_agent:
- qa_agent:
- reviewer_agent:

Each agent MUST only act within its assigned scope.

---

### Dependencies

- List dependent tasks or features
- Include blocking relationships if any

---

### Edge Cases

- Explicit list of edge cases
- Must include invalid inputs and permission failures where relevant

---

### Notes

- Any additional context
- Business rules
- Constraints
- Clarifications from project manager

---

## Task State Rules

Valid states:

- TODO
- IN_PROGRESS
- IN_REVIEW
- TESTING
- DONE

Rules:

- Only one active state per task
- QA agent can move task to TESTING
- Reviewer agent can move task to IN_REVIEW or DONE
- Backend/frontend agents can only set IN_PROGRESS or IN_REVIEW (if no tests required)

---

## Enforcement Rules

- Agents MUST NOT invent missing requirements
- Agents MUST request clarification if any section is unclear
- Agents MUST reject tasks missing acceptance criteria
- Agents MUST ensure tasks are implementable without assumptions
