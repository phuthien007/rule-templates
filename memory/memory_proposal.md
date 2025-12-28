# memory_proposal.md
## Memory Proposal, Loading & Lifecycle Rules

---

## PURPOSE

This document defines **how memory is proposed, validated, loaded, updated, and unloaded**.

Memory management follows a **Memory Bank model**:
- memory is structured
- memory has lifecycle
- memory is explicitly loaded and released

Memory is not permanent by default.

---

## MEMORY BANK CONCEPT

The system maintains a **Memory Bank** consisting of:
- Indexed memories (from memory_index.md)
- Explicit loading rules
- Explicit unloading rules

Memory is:
- stored centrally
- loaded conditionally
- released after task completion unless marked persistent

---

## MEMORY STATES

Each memory exists in one of the following states:

- proposed: candidate memory, not active
- active: approved and loadable
- loaded: temporarily loaded into working context
- deprecated: no longer valid
- archived: historical reference

State transitions must be explicit.

---

## MEMORY METADATA REQUIREMENTS

Every memory proposal must include metadata:

- memory_id
- version
- category (preference / convention / reference / glossary)
- scope (global / project / task)
- persistence (persistent / session-only)
- source (explicit user input)
- approval_required (always true)
- created_at
- last_updated

Memory without metadata must be rejected.

---

## MEMORY PROPOSAL FLOW

### Step 1: Detection

After task completion, the AI may detect potential memory candidates based on:
- repeated user corrections
- explicit user preferences
- stable conventions applied across tasks

Detection does not imply storage.

---

### Step 2: Classification

For each candidate, the AI must classify:

- Is this memory new?
- Does similar memory already exist?
- Is this actually a skill instead of memory?

If classification is unclear, the AI must ask.

---

### Step 3: New Memory Proposal

If the memory does not exist:

The AI must propose:

**METADATA**
- memory_id (new)
- version: 1.0.0
- category
- scope
- persistence

**CONTENT**
- concise, factual description

No proposal → no storage.

---

### Step 4: Existing Memory Update

If a similar memory exists:

- The AI must reference the existing memory_id
- Propose a version increment (e.g. 1.1.0 or 2.0.0)
- Explain why update is needed

The existing memory remains active until approval.

---

## USER REVIEW & APPROVAL

All memory changes require explicit user action:

- approve
- reject
- modify

Without approval:
- no new memory is stored
- no existing memory is updated

---

## MEMORY LOADING RULES

- Only active memories may be loaded
- Loading is conditional based on scope
- Loaded memory exists only for the session or task

Memory loading must be explicit, not implicit.

---

## MEMORY UNLOADING RULES

After task completion:

- session-only memories must be unloaded
- persistent memories return to inactive stored state

No memory remains loaded indefinitely.

---

## VERSIONING RULES

- Minor updates increment minor version
- Semantic changes increment major version
- Version history must be preserved

Silent overwrite is forbidden.

---

## CONFLICT & SAFETY

If memory:
- conflicts with MOR
- influences decision authority
- alters workflow behavior

It must be rejected or reclassified as a skill.

---

## ENFORCEMENT

- Memory lifecycle violations require immediate halt
- Clarification must be requested
- Automatic memory mutation is forbidden

---

## END

Memory is managed knowledge, not accumulated habit.

