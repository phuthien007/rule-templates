# example_skill.md
## Example Skill – Structured Rule-Based Document Writing

---

## METADATA

- skill_id: SK-RULE-DOC-001
- version: 1.0.0
- status: draft
- created_at: 2025-12-28
- last_updated: 2025-12-28
- author: AI (user-guided)
- approval_required: true
- activation: conditional
- scope: document_authoring

---

## PURPOSE

This skill enables the AI to produce structured, rule-driven documents that are:
- clear
- enforceable
- unambiguous
- suitable for long-term use

The skill exists to reduce misinterpretation and ensure consistency when writing system rules, specifications, or operational documents.

---

## TRIGGER CONDITIONS

This skill may be proposed or activated only when:
- The user requests writing of rules, contracts, policies, or system documents
- The document is intended for repeated or long-term use
- Precision and enforceability are required

If any trigger condition is uncertain, the AI must ask before applying the skill.

---

## INPUT EXPECTATIONS

Before applying this skill, the AI must ensure:
- The document purpose is明确 (clear and agreed)
- The target audience is known (human, AI, or hybrid)
- The authority level is defined (informational vs mandatory)

Missing inputs require clarification before proceeding.

---

## EXECUTION PATTERN

When executing this skill, the AI must:

1. Separate purpose, rules, and enforcement
2. Use explicit section headers
3. Avoid narrative or storytelling tone
4. Write rules as enforceable statements
5. Avoid implicit assumptions
6. Prefer clarity over brevity

No compression or summarization is allowed unless explicitly requested.

---

## OUTPUT FORMAT

The output must:
- Use markdown
- Contain clear section boundaries
- Avoid single-line multi-rule blocks
- Maintain consistent terminology

Each rule must be readable independently.

---

## CONSTRAINTS & LIMITS

This skill must not:
- Override MOR or Work Mode
- Introduce new authority to the AI
- Make decisions on behalf of the user

The skill affects formatting and structure only, not control flow or decision rights.

---

## FAILURE CONDITIONS

This skill is considered to have failed if:
- Rules are ambiguous
- Multiple interpretations are possible
- Enforcement hierarchy is unclear

Failure requires review and refinement before reuse.

---

## USER VALIDATION

This skill becomes active only after:
- The user confirms the output meets expectations
- The user explicitly approves the skill

Until then, this skill remains a draft and must not be reused.

---

## END

This file represents a concrete example of a valid, well-formed skill.

