---
name: create-adr
description: >
  Synthesize viable investigations into a concise proposed ADR.
  Use when user says "create ADR for {feature-name}".
  Reads all investigations, identifies viable ones, generates ADR with Context/Options/Decision/Invariants/Consequences sections.
---

# Create ADR from Investigations

Synthesize viable investigations into a concise proposed ADR.

**Usage**: When user says "create ADR for {feature-name}"

## Instructions

1. **Read all investigations** in `docs/features/{feature-name}/investigations/`

2. **Identify viable investigations**: Status should be "Viable" or "In Progress" (not "Rejected")

3. **Generate ADR number**: Use format `{YYMM}` based on current date (e.g., 2512 for Dec 2025)

4. **Create ADR** at `docs/features/{feature-name}/adr-{YYMM}-{topic}.md`:

```markdown
# ADR-{YYMM}: {Title}

**Status**: Proposed
**Date**: {YYYY-MM-DD}
**Feature**: {feature-name}

## Context
{1-2 paragraphs: The problem from _feature.md, key constraints}

## Options Considered

1. **{Approach A}** - {one line summary} *(rejected: brief reason)*
2. **{Approach B}** - {one line summary} *(viable)*
3. **{Approach C}** - {one line summary} *(viable)*

## Decision

{1-2 paragraphs: What approach we chose and why. Reference the winning investigation(s).}

## Invariants

| ID | Invariant | Status | Verified by |
|----|-----------|--------|-------------|
| INV-1 | {A payment is captured at most once per order, even when the request is retried} | confirmed | property test |

## Consequences

- {Impact on codebase}
- {What becomes easier}
- {What becomes harder or needs follow-up}
```

5. **Carry the invariants**: Merge the Invariants tables of the investigations the decision
   uses, dropping those that belonged only to rejected approaches and renumbering without gaps.
   Keep each one's status. Fill **Verified by** with how a change could be caught breaking it:
   `property test` (it holds for every input or sequence: "at most once", "never", "for any"),
   `example test`, `type or schema` (the compiler or a constraint enforces it), or
   `review only` (say why it cannot be tested). If any are still `proposed`, list them in the
   output and ask the user to confirm, edit or strike them; never mark one `confirmed` yourself.
   If no investigation had any, propose them as `create-investigation` describes, or write
   `None: {reason}`.

6. **Keep it concise**: No code snippets, no implementation checklists, no phase tracking. Just the decision and rationale.

7. **Update `readme.md`**:
   - Change status to "Decided"
   - Add link to ADR in Decision section
   - Mark synthesized investigations as "Merged"

8. **Output**: Show the ADR content and confirm next steps (implement, then accept ADR)

## ADR Principles

- **Context**: Why we needed to decide (not how we'll implement)
- **Decision**: What we chose and why (not the full investigation details)
- **Invariants**: What must stay true, stated as behavior (not how we will test it)
- **Consequences**: What changes as a result (both positive and negative)
