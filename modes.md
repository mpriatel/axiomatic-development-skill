<!-- MIT License | Copyright (c) 2026 Mark Priatel | https://github.com/mpriatel/axiomatic-development-skill -->

# Axiomatic Development — Initialize & Audit Modes

## Initialize Mode

Use when a codebase has no axioms. The goal is to reverse-engineer the implicit architectural constraints already embedded in the code and make them explicit, machine-readable axiom files.

Axioms capture the *original intent and design* of the system so that future agents (and developers) can build on the codebase without unknowingly violating its foundational decisions.

### Phase 1 — Codebase Survey

Explore the codebase broadly to understand its structure, patterns, and conventions. The survey covers six dimensions:

1. **Project structure:** Top-level directories, entry points, config files, dependency manifests.
2. **Tech stack:** Languages, frameworks, build systems, key libraries.
3. **Data layer:** Models/schemas, database technology, migration patterns, relationships.
4. **API surface:** API style (REST, GraphQL, RPC), endpoint patterns, auth mechanisms.
5. **Frontend architecture:** Component organization, routing, state management, styling approach.
6. **Cross-cutting concerns:** Auth, logging, error handling, multi-tenancy, caching.

**Context strategy:** These dimensions are independent. Use explore subagents to survey multiple dimensions in parallel (up to 4 concurrently). Each subagent should return a structured summary — not raw file contents — covering: key files found, patterns observed, conventions detected, and notable inconsistencies.

Do not attempt to read every file. Use semantic search, directory listings, and representative samples.

### Phase 2 — Domain Discovery

Based on the survey, propose a set of **axiom domains** — the distinct areas of the codebase that have their own architectural rules.

Present the domains to the user as a list:

```
Proposed axiom domains:
1. Schema & Data Model — models, relationships, identity, tenancy
2. API Design — endpoint patterns, naming, versioning
3. Frontend Layout — component structure, routing, styling conventions
4. Authentication & Authorization — auth flow, RBAC, session management
5. [etc.]
```

For each domain, include a one-line summary of what it covers.

**Wait for user approval.** The user may add, remove, merge, or rename domains. Do not proceed until the domain list is confirmed.

### Phase 3 — Axiom Extraction (per domain)

Process one domain at a time. Complete the full cycle (analyze → draft → approve → write) for each domain before starting the next.

**For each domain:**

1. **Analyze the code.** Read key files, identify patterns, and note conventions that are consistently followed. Use an explore subagent if the domain spans many files — it should return a summary of patterns found, not raw code.
2. **Distinguish axioms from implementation details.** An axiom is a constraint that, if violated, would break the system's coherence or intent. An implementation detail is a choice that could reasonably be different.
   - Axiom: "All models use UUID v4 primary keys" (changing this would break ID generation, API contracts, and client assumptions).
   - Not an axiom: "Models are defined in `models/` directory" (a convention, but moving a file doesn't break anything).
3. **Draft axioms** following the format in [axiom-format.md](axiom-format.md). For each axiom, include:
   - The declarative constraint (MUST/MUST NOT/SHOULD)
   - The rationale (why this constraint exists — infer from the code's behavior)
   - Corollaries (specific implications an agent would need to know)
4. **Present the drafted axioms to the user** for the current domain. Explain what code evidence supports each axiom.
5. **Iterate.** The user may accept, reject, reword, or split axioms. Refine until approved.
6. **Write the axiom file** only after user approval. Create `design_docs/axioms/axioms_{domain}.md`.
7. **Summarize and advance.** After writing the file, produce a one-paragraph summary of the domain's axioms. This summary persists in context for cross-referencing. Do not carry forward raw code analysis from this domain into the next.

After all domains are complete:

8. **Create `design_docs/axioms/INDEX.md`** mapping each file to its domain and trigger conditions.

### Initialize — Key Principles

- **Extract, don't invent.** Axioms must reflect what the code *already does*, not what it *should* do. If the code is inconsistent, note the inconsistency and ask the user which pattern is canonical.
- **Preserve intent.** The purpose of initialization is to capture the original designer's intent so future changes don't erode it. When rationale isn't obvious from code alone, ask the user.
- **Machine-first authoring.** Every axiom must be precise enough that an agent can check compliance without subjective judgment. Avoid "clean code" platitudes.
- **One domain at a time.** Complete one domain fully (survey → draft → approve → write) before starting the next. This keeps the user engaged and prevents context overload.

---

## Audit Mode

Use when axioms exist but the codebase may have drifted from them. The goal is to identify violations, gaps, and stale axioms.

### Phase 1 — Plan the Audit

1. Read `design_docs/axioms/INDEX.md` to get the full domain map.
2. Present the domain list to the user and confirm scope. The user may choose to audit all domains or a subset.
3. Determine domain order. Audit the most critical or most-changed domains first if the user has a preference.

### Phase 2 — Audit One Domain at a Time

Process each domain as an independent unit. Do not load multiple axiom files simultaneously.

**For each domain:**

1. **Read the axiom file** for this domain. Fresh read — do not rely on prior context.
2. **Search the codebase** for code that falls under the axiom's domain. Use explore subagents for domains that span many files — each subagent checks a subset of axioms/corollaries and returns structured findings.
3. **Check compliance.** For each axiom statement and corollary, verify that the code satisfies it.
4. **Classify findings** into four categories:

| Category | Meaning | Action |
|----------|---------|--------|
| **Violation** | Code contradicts an axiom. | Must be fixed or axiom must be updated. |
| **Drift** | Code partially follows the axiom but has deviated in some areas. | Identify the drifted areas; decide whether to fix code or update axiom. |
| **Gap** | A pattern exists in code that no axiom covers. | Propose a new axiom. |
| **Stale axiom** | An axiom references patterns or constraints that no longer exist in the codebase. | Propose removing or updating the axiom. |

5. **Present the domain report immediately.** Do not wait until all domains are audited. Use this format:

```
### [Domain] — axioms_{domain}.md

#### Violations
- §{N} ({Axiom Title}): {What the code does} vs {what the axiom requires}.
  Files: {list of files}
  Severity: {high | medium | low}

#### Drift
- §{N} C{N}.{M}: {Description of partial compliance}.
  Files: {list of files}

#### Gaps
- Observed pattern: {description}
  Suggested axiom domain: {existing file or new file}
  Draft: {one-line axiom statement}

#### Stale
- §{N} ({Axiom Title}): {Why this axiom appears outdated}.
```

6. **Summarize and advance.** Produce a brief summary of the domain's health (e.g., "3 violations, 1 drift, 0 gaps, 1 stale"). This summary persists in context for the final rollup. Do not carry forward raw code analysis into the next domain.

### Phase 3 — Resolution

After all domains are audited (or after each domain, if the user prefers), resolve findings:

- **Violations:** Fix the code, or update/remove the axiom.
- **Drift:** Realign the code, or relax the axiom to match current practice.
- **Gaps:** Accept the proposed axiom, modify it, or decline.
- **Stale:** Remove the axiom, update it, or keep it if the code should be brought back into compliance.

The agent proposes changes but does not write axiom files or fix code without explicit user approval for each item.

### Audit — Key Principles

- **Evidence-based.** Every finding must cite specific files and line ranges. No vague "the code seems inconsistent."
- **Non-judgmental.** Drift is not failure — codebases evolve. The audit identifies divergence; the user decides what's intentional.
- **Complete coverage.** Every axiom and corollary must be checked. If a corollary can't be verified (e.g., requires runtime testing), note it as "unverifiable in static analysis."
- **Prioritized output.** Present violations before drift, drift before gaps, gaps before stale. Within each category, order by severity or impact.
- **Incremental delivery.** Report per-domain as you go. Do not accumulate all findings for a single output — context will be lost in long audits.
