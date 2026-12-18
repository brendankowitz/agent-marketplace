---
name: create-investigation
description: >
  Add an investigation exploring one approach within a feature area.
  Use when user says "investigate {topic} for {feature-name}" or "create investigation {feature-name} {topic}".
  Creates investigation file with approach, tradeoffs, invariants, alignment checklist, and evidence sections.
---

# Create Investigation

Add an investigation exploring one approach within a feature area.

**Usage**: When user says "investigate {topic} for {feature-name}" or "create investigation {feature-name} {topic}"

## Instructions

1. **Verify feature exists**: Check `docs/features/{feature-name}/readme.md` exists

2. **Create investigation file** at `docs/features/{feature-name}/investigations/{topic}.md`:

```markdown
# Investigation: {Topic}

**Feature**: {feature-name}
**Status**: In Progress
**Created**: {YYYY-MM-DD}

## Approach
{Describe this approach - what would we build, how would it work?}

## Tradeoffs

| Pros | Cons |
|------|------|
| {benefit} | {drawback} |

## Invariants
Rules that must always hold if this approach ships: observable behavior, not implementation.
Each one should be checkable, so that a test could fail if it broke.

| ID | Invariant | Status |
|----|-----------|--------|
| INV-1 | {e.g. A payment is captured at most once per order, even when the request is retried} | proposed |

## Alignment

- [ ] Follows architectural layering rules
- [ ] Developer Experience (works with minimal setup)
- [ ] Specification compliance (if applicable)
- [ ] Consistent with existing patterns

## Evidence
{Research findings, code exploration, prior art from similar systems, relevant specs}

## Verdict
*Pending evaluation*
```

3. **Research the approach**:
   - Search codebase for related patterns
   - Check existing ADRs for relevant decisions
   - Look for prior art in similar systems if applicable
   - Document findings in Evidence section

4. **Propose invariants**: Draft the rules this approach must never break, from the feature's
   goal, specs, existing code and its tests. Prefer business rules ("a refund never exceeds
   the captured amount") over technical ones ("the cache is warm"), and sentences a test
   could fail on over aspirations ("the service is robust"). Mark every one you write
   `proposed`; only a person marks one `confirmed`. Ask the user to confirm, edit or strike
   them. If none apply (pure tooling, docs, a mechanical refactor), write `None: {reason}`.

5. **Generate alternatives** (quint-style): If this is the first investigation for a feature, briefly note 2-3 other approaches worth investigating. These become future investigation candidates.

6. **Update `readme.md`**: Add row to Investigations table with status "In Progress"

## Naming Convention

Use kebab-case for investigation topics: `eager-loading`, `strategy-pattern`, `channel-based`

## Why invariants

Invariants are the part of correctness a model cannot infer reliably: they are domain
decisions. Written here, they flow into the ADR and from there into implementation and
review: each confirmed invariant should end up with a test that fails if it breaks, and
they are what property-based tests are generated from.
