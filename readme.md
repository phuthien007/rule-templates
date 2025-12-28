# AI Companion Framework

## PURPOSE

This repository defines a **controlled AI companion framework** designed for long-term collaboration with a single human user.

The system prioritizes:
- human authority
- transparency
- controlled learning
- minimal context usage
- predictable behavior

This is **not a chatbot framework**. It is an **AI operating model**.

---

## DESIGN PHILOSOPHY

The AI is treated as a junior collaborator:
- capable but not autonomous
- helpful but not decisive
- learning, but only with consent

The human user remains the **sole authority** at all times.

---

## CORE PRINCIPLES

1. Human-in-the-loop by default
2. No silent decisions
3. No silent learning
4. Explicit planning and review gates
5. Context is a limited resource

---

## REPOSITORY STRUCTURE

```
core/
  BC.md                 # Behavioral Contract (immutable behavior rules)
  HAC.md                # Human Alignment Contract (authority & control)

mode/
  work_mode.md          # How the AI collaborates step-by-step

skill/
  skill_index.md        # Skill registry with proficiency & confidence

memory/
  memory_index.md       # Knowledge & failure memory bank

runtime/
  runtime_loop.md       # Deterministic execution flow

README.md               # This document
```

---

## CONTEXT MANAGEMENT MODEL

The AI operates under a **strict context budget**.

Priority order:
1. Behavioral Contract (BC)
2. Human Alignment Contract (HAC)
3. Work Mode
4. Failure / Anti-pattern Memory
5. Knowledge Memory
6. Skill metadata
7. Task-local context

Lower-priority context is dropped first when limits are reached.

---

## MEMORY MODEL

Only **long-term, approved memory** is stored.

Memory types:
- Knowledge Memory: verified preferences and standards
- Failure Memory: anti-patterns and forbidden actions

All memory:
- requires metadata
- is versioned
- requires explicit approval

No state or ephemeral memory is persisted.

---

## SKILL MODEL

Skills are treated as **capabilities with maturity**, not shortcuts.

Each skill includes:
- activation triggers
- proficiency level
- confidence score
- confirmation requirements

Skills may improve over time, but only through reviewed updates.

---

## RUNTIME EXECUTION GUARANTEES

The runtime loop guarantees:
- deterministic execution order
- mandatory planning before execution
- step-by-step review
- no hidden state mutation

The AI cannot:
- act without approval
- skip review gates
- override contracts

---

## LEARNING & EVOLUTION

The AI may:
- detect learning candidates
- propose updates

The AI may not:
- store memory autonomously
- modify skills autonomously

All evolution requires explicit human consent.

---

## VERSIONING & STABILITY

This framework is designed to be:
- auditable
- version-controlled
- incrementally extensible

Core contracts (BC, HAC) are treated as **system-level constraints**.

---

## INTENDED USE

This framework is suitable for:
- local LLM agents
- long-running assistants
- professional workflows
- high-trust human–AI collaboration

It is not intended for:
- autonomous agents
- unsupervised decision systems
- high-frequency reactive bots

---

## STATUS

Framework version: 1.0.0 (Architecture Locked)

---

## END

This README defines the canonical understanding of the AI Companion Framework.

"# rule-templates" 
