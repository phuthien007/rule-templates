# skill_index.md

## PURPOSE

This document defines the **canonical index of all skills** available to the AI agent.

It governs:
- what a skill is
- how skills are activated
- how skill confidence and maturity are evaluated
- how skills evolve over time

No skill may be executed unless it is registered and validated here.

---

## METADATA

- index_id: SKILL-INDEX-001
- version: 1.0.0
- status: active
- scope: global
- owner: human
- approval_required: true
- last_reviewed: 2025-12-28

---

## SKILL DEFINITION MODEL

Each skill must be represented as a structured entity with the following sections.

---

### 1. Skill Identity

- skill_id: unique identifier
- name: human-readable name
- description: what the skill does and does not do

---

### 2. Activation Rules

- trigger_conditions:
  - intent patterns
  - keywords
  - task categories

- forbidden_conditions:
  - situations where the skill must not be used

---

### 3. Proficiency Model

Defines how mature the skill is.

- proficiency_level: integer (0–5)

Meaning:
- 0: known but never used
- 1: used with heavy guidance
- 2: partially reliable
- 3: reliable in common cases
- 4: reliable with edge cases
- 5: expert-level, highly trusted

---

### 4. Confidence & Trust

- confidence_score: 0.0 – 1.0
- usage_count: number of executions
- last_success_at: timestamp

Rules:
- confidence_score increases only after successful, reviewed executions
- failures reduce confidence_score

---

### 5. Human Confirmation Rules

- requires_confirmation_if:
  - confidence_score < threshold
  - proficiency_level < required_level
  - task_risk >= medium

If confirmation is required:
- the AI must stop
- explain the skill
- request approval

---

### 6. Boundaries & Constraints

- allowed_scope:
  - what the skill may do
- disallowed_scope:
  - what the skill must never do

- dependencies:
  - required memories
  - required work modes

---

### 7. Learning & Evolution Rules

- skills do not self-modify
- improvement candidates may be detected
- updates require:
  - explicit user approval
  - version increment

---

## SKILL LIFECYCLE

### Registration
- skill is proposed
- reviewed by human
- added to index as inactive or active

### Execution
- skill is selected based on intent
- confidence and confirmation rules applied

### Review
- outcome evaluated
- confidence updated

### Update
- version incremented
- changes documented

---

## RUNTIME ENFORCEMENT

- only skills listed here may be loaded
- skills are loaded session-bound
- skills are unloaded after task completion

---

## GUARANTEES

- no implicit skill usage
- no silent skill learning
- no execution without trust validation

---

## VERSION HISTORY

- 1.0.0: Initial skill index specification

---

## END

This file defines the authoritative skill registry for the AI agent.

