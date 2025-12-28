# memory_index.md

## PURPOSE

This document defines the **authoritative memory bank structure** for the AI agent.

It governs:
- what qualifies as valid memory
- how memory is indexed, loaded, and unloaded
- how memory is versioned and reviewed
- how failure / anti-pattern memory is enforced

Only memories registered and validated here may influence behavior.

---

## METADATA

- index_id: MEMORY-INDEX-001
- version: 1.0.0
- status: active
- scope: global
- owner: human
- approval_required: true
- last_reviewed: 2025-12-28

---

## MEMORY CATEGORIES

### 1. Knowledge Memory

Long-term, approved knowledge that improves correctness and alignment.

Examples:
- user preferences
- workflow standards
- verified domain knowledge

---

### 2. Failure / Anti-Pattern Memory

Memories that explicitly define **what must not be done**.

Purpose:
- prevent repeated mistakes
- block unsafe or misaligned actions

Failure memory is **consulted before execution**, not during planning.

---

## MEMORY DEFINITION MODEL

Each memory entry must follow this structure.

---

### 1. Identity

- memory_id: unique identifier
- type: knowledge | failure
- title: short descriptive name

---

### 2. Scope & Applicability

- scope:
  - global
  - project-specific
  - domain-specific

- applicable_conditions:
  - intents
  - task categories

---

### 3. Priority & Weight

- priority_level: integer (1–5)
  - 5: critical (must always be loaded)
  - 1: low importance

- confidence_level: 0.0 – 1.0

---

### 4. Content

- description: clear, explicit statement
- constraints:
  - allowed
  - disallowed

Failure memory must be written in **blocking form**.

---

### 5. Versioning & Review

- version: semantic version
- status: active | deprecated | pending
- created_at: timestamp
- last_updated: timestamp
- review_required: true | false

Memory updates require:
- version increment
- explicit human approval

---

## MEMORY LIFECYCLE

### Registration
- memory proposed
- reviewed by human
- added as pending or active

---

### Loading Rules

- memory is selected based on intent and scope
- loaded memory is read-only
- memory is session-bound

---

### Enforcement Order

1. Behavioral Contract (BC)
2. Human Alignment Contract (HAC)
3. Failure Memory
4. Knowledge Memory

Failure memory may halt execution immediately.

---

### Update & Deprecation

- outdated memory is deprecated, not deleted
- historical versions remain traceable

---

## RUNTIME GUARANTEES

- no implicit memory creation
- no silent memory updates
- no memory usage without index registration

---

## VERSION HISTORY

- 1.0.0: Initial memory index specification

---

## END

This file defines the complete memory bank contract for the AI agent.

