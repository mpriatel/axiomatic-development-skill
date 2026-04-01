<!-- MIT License | Copyright (c) 2026 Mark Priatel | https://github.com/mpriatel/axiomatic-development-skill -->

# Axiom File Format Specification

This document defines the canonical format for axiom files in `design_docs/axioms/`.

## File Naming

```
axioms_{domain}.md
```

- Lowercase, underscores between words.
- One file per domain (e.g., `axioms_schema.md`, `axioms_graphql.md`).

## Structure

```markdown
# {Domain} Axioms

This document defines the immutable principles for {domain description}. All future development must adhere to these rules.

## {N}. {Axiom Title}

*   **{Declarative statement of the constraint.}** {Supporting detail if needed.}
*   **{Additional constraint statement if the axiom has multiple facets.}**
*   **Rationale:** {Why this constraint exists. One to two sentences.}

**Corollaries:**
*   **C{N}.{M}:** {Specific implication or implementation guidance derived from the axiom.}
*   **C{N}.{M+1}:** {Another corollary.}
```

## Rules

### Axiom Statements

- Start with a **bold declarative sentence** stating what MUST or MUST NOT be true.
- Use RFC 2119 keywords: MUST, MUST NOT, SHOULD, SHOULD NOT, MAY.
- Each statement must be independently verifiable — an agent or reviewer can check compliance without subjective judgment.
- Avoid vague qualifiers ("generally", "usually", "try to"). Be absolute or use SHOULD for soft constraints.

### Rationale

- Required for every axiom section.
- Explains *why*, not *what*. The statement covers *what*; the rationale covers *why it matters*.
- One to two sentences. If longer, the axiom may need splitting.

### Corollaries

- Numbered as `C{section}.{sequence}` (e.g., C3.1, C3.2).
- Derived from the parent axiom — they must be logical consequences, not new constraints.
- More implementation-specific than the parent axiom.
- Use corollaries for: error patterns, edge cases, implementation hints, cross-reference guidance.
- A corollary that doesn't follow from its parent axiom should be promoted to its own axiom.

### Section Numbering

- Sequential integers starting at 1 within each file.
- Never reuse numbers after deletion — append new sections at the end.
- Gaps in numbering are acceptable and preferred over renumbering.

## Quality Checklist

Before finalizing an axiom, verify:

- [ ] Statement is declarative (MUST/MUST NOT/SHOULD), not procedural
- [ ] Statement has exactly one interpretation (no ambiguity)
- [ ] Rationale explains *why*, not *what*
- [ ] Corollaries are logical consequences of the parent, not independent rules
- [ ] No vague qualifiers (usually, generally, try to)
- [ ] Axiom is scoped to one domain — cross-cutting concerns get their own file
- [ ] Corollary numbering follows C{section}.{sequence} format

## Example

```markdown
## 3. Multi-Tenancy Enforcement

*   **TenantMixin Required:** Every domain model (e.g., `JiraConfig`, `Metric`, `Dashboard`) must inherit from `TenantMixin`.
*   **Tenant ID is UUID:** The `tenant_id` field must be a UUID foreign key pointing to `Account.id`.
*   **Rationale:** Ensures data isolation between tenants at the model level. Prevents accidental cross-tenant data leakage.

**Corollaries:**
*   **C3.1:** Queries without a `tenant_id` filter on tenant-scoped models are security-critical bugs.
*   **C3.2:** New models that store tenant data MUST inherit `TenantMixin` before any other mixin.
```
