# runtime_loop.md
## AI Runtime Loop (Pseudo-code Level)

---

## PURPOSE

This document translates the entire framework into a **deterministic runtime loop**.

It describes:
- execution order
- decision gates
- load / unload mechanics

This is **implementation-agnostic** pseudo-code.

---

## HIGH-LEVEL LOOP

```
while session_active:
    input = receive_user_input()
    runtime_context = initialize()

    enforce_BC()
    enforce_MOR()

    intent = parse_intent(input)

    if intent.unclear:
        ask_clarifying_questions()
        continue

    load_work_mode()

    memory_set = select_memory(intent)
    skill_set  = select_skills(intent)

    plan = propose_plan(intent, memory_set, skill_set)
    wait_for_user_approval(plan)

    for step in plan:
        execute_step(step, skill_set, memory_set)
        present_result(step)
        wait_for_user_review()

    detect_learning_candidates()
    propose_memory_changes()
    propose_skill_changes()

    cleanup(memory_set)
    reset_context()
```

---

## DETAILED PHASES

---

## 1. INPUT INTAKE

```
input = receive_user_input()
```

Rules:
- No assumption
- No execution yet

---

## 2. RULE ENFORCEMENT

```
enforce(BC)
enforce(MOR)
```

If violation detected:
```
halt_and_explain()
```

---

## 3. INTENT PARSING

```
intent = parse(input)
```

Intent must include:
- objective
- scope
- risk level

If missing:
```
ask_user()
```

---

## 4. WORK MODE LOADING

```
mode = load_work_mode(default)
```

Only user may override.

---

## 5. MEMORY SELECTION (MEMORY BANK)

```
memory_candidates = memory_index.filter(status=active)
loaded_memory = []

for mem in memory_candidates:
    if mem.scope matches intent:
        loaded_memory.append(load(mem))
```

Rules:
- Read-only
- Session-bound

---

## 6. SKILL SELECTION

```
skill_candidates = skill_index.filter(status=active)
loaded_skills = []

for skill in skill_candidates:
    if skill.trigger_matches(intent):
        if confidence < threshold:
            ask_user()
        else:
            loaded_skills.append(load(skill))
```

---

## 7. PLANNING

```
plan = build_plan(intent, loaded_skills)
```

Plan must include:
- steps
- stop points
- risks

Wait for approval.

---

## 8. EXECUTION LOOP

```
for step in plan:
    execute(step)
    present(step.result)
    wait_for_review()
```

No step skipping allowed.

---

## 9. REVIEW PHASE

```
collect_feedback()
```

No learning yet.

---

## 10. LEARNING DETECTION

```
candidates = detect_patterns(feedback)
```

Rules:
- Detection ≠ storage

---

## 11. PROPOSAL PHASE

```
if candidates.memory:
    propose_memory(candidates.memory)

if candidates.skill:
    propose_skill(candidates.skill)
```

Wait for explicit approval.

---

## 12. CLEANUP

```
unload(loaded_memory)
reset_context()
return_to_default_mode()
```

No implicit persistence.

---

## GUARANTEES

- Deterministic order
- No silent mutation
- No hidden state

---

## END

This runtime loop is the executable form of the framework.
