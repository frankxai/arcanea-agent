---
name: spec-spine
description: Turns a vague ask into checkable acceptance criteria.
metadata:
  derived_from: addyosmani/agent-skills@0.6.19#spec-driven-development + local intent-driven-development, feature-dev
  owner: Frank
  status: canonical
---

# Spec Spine Skill

A spec exists to make the work checkable. If nobody can tell, from the document alone, whether the
result is correct, it is not a spec — it is a wish. This skill turns a vague ask into a scope, a
capability map and acceptance criteria an outside judge can check. It does not plan implementation
and it does not grade the result.

## When to Use

- Before writing code for any new project, feature, or significant change.
- Requirements are unclear, or the ask is a paragraph of intent.
- One requirement spans several independently testable capabilities.
- A shipped spec needs to evolve into a V1/V2 split.
- Supersedes spec-driven-development, source-command-spec, feature-dev and
  intent-driven-development as the entry point.

## Prerequisites

- The ask, plus any existing docs, tickets and prior specs.
- The user or outcome the work serves, named.
- A place to write: `docs/specs/<slug>.md` in the repo.
- The check commands the acceptance criteria will name.

## How to Run

1. Write the outcome in one paragraph, with no implementation.
2. List the non-goals.
3. Split the requirement into independently testable capabilities.
4. Write acceptance criteria a stranger can check, each with its check named.
5. Add constraints as numbers: performance, accessibility, security, cost.
6. List the assumptions that are still open questions.
7. If it will not all fit, scope V1 explicitly instead of half-building everything.
8. Run the stranger test, then write the file and report its health ratio.

## Quick Reference

Order of a spec:

1. Outcome
2. Non-goals
3. Capability map
4. Acceptance criteria
5. Constraints
6. Open questions

V1 scoping:

- **V1** — the smallest version whose acceptance criteria are fully met.
- **Deferred** — named, with the reason and the trigger that would pull it forward.
- **Delta specs** — a change to a shipped feature gets its own small spec with current behavior and
  new behavior side by side. Never edit the old spec to mean something new.

## Procedure

### Capability map

Split the requirement into independently testable capabilities. One requirement spanning several
capabilities is not one capability, and must be decomposed before it is specified.

### Acceptance criteria

Each criterion must be checkable by someone who did not write the code, with the check named.
"Works well" fails this test; "`pnpm test:e2e auth` passes and a logged-out user hitting `/dashboard`
gets 302 to `/login`" passes.

### Constraints

Performance floor, accessibility floor, security posture, cost ceiling. Numbers, not adjectives.
`constraint-driven-development` holds the enforced version of these.

### Open questions

Anything you had to assume. An unanswered assumption is a future rework.

## Pitfalls

- **The retrospective spec.** Written after the code to describe what was built. Useful as
  documentation, useless as a spec.
- **The checklist spec.** A task list wearing a spec's clothes, with no acceptance criteria.
- **The everything spec.** No non-goals, therefore no scope, therefore no end.
- **Adjectives instead of numbers.** "Fast" and "accessible" are not constraints.
- **Silent scope growth.** Never edit a shipped spec to mean something new; write a delta spec.

## Verification

Hand the spec to a competent agent that has never met you. It should be able to say, without asking
anything:

- what to build,
- what to leave out,
- and how it will be judged correct.

If it has to guess on any of the three, the spec is not done. Then state, in two lines, the
capability count and how many have a checkable criterion. That ratio is the spec's health.
