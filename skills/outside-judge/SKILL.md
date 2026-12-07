---
name: outside-judge
description: Decides whether work is done using proof from elsewhere.
metadata:
  derived_from: pstack principle-prove-it-works + officer-corps + verification-loop
  owner: Frank
  status: canonical
---

# Outside Judge Skill

Decides whether work is actually done, using something other than the model that did it. The only
sentence this skill exists to stop is "I've fixed it." It ranks the proof, keeps maker separate from
checker, and starts from refutation.

## When to Use

- A claim of "fixed", "done", "shipped", "passing" or "verified" is about to be made.
- Before a merge or a deploy.
- After any bug fix.
- The user asks "did you actually check", "prove it", or "show me".

## Prerequisites

- The exact command, test or measurement that decides the claim.
- The artifact: the diff, the build, or the running instance.
- A fresh-context reviewer for anything irreversible or security-sensitive.
- `terminal` to run the judge, and `read_file` for the diff when reasoning is all you have.

## How to Run

1. State the claim in one line.
2. Pick the highest rung of the evidence ladder you can actually reach.
3. Run the judge and capture its real output.
4. Write the four-part claim, including the gap.
5. If the top rung is out of reach, name the rung you used and the cheapest path to a real judge.

## Quick Reference

| Rung | Proof | Trust |
|---|---|---|
| 5 | A held-out measurement that would fail if the work were wrong | Strong |
| 4 | A test or benchmark that fails before and passes after | Strong |
| 3 | A reproduction of the reported symptom, before and after | Good |
| 2 | Running the thing and reading real output | Acceptable |
| 1 | Reading the diff and reasoning about it | **Not evidence** |
| 0 | Confidence, or "should work" | **Never** |

## Procedure

### Maker is not checker

The agent that produced the work may not be the one that signs it off. In practice:

- If you wrote it, run the judge, do not reason as the judge.
- If a subagent wrote it, you are the judge — and you must try to break it, not confirm it.
- On anything irreversible or security-sensitive, spawn a fresh-context reviewer that never saw the
  reasoning, and give it the diff only.

### Refutation default

Start from "this is broken" and try to prove it. Concretely:

1. Name the strongest way the work could be wrong.
2. Build the smallest thing that would expose it.
3. Run it.
4. Only if the attempt fails twice do you accept.

A negative case you tried and passed is worth more than ten positive cases.

### Claim format

Every completion claim carries four parts:

```
Claim:    <what is now true>
Judge:    <rung number> - <the exact command, test, or measurement>
Result:   <the actual output, trimmed>
Gap:      <what this does NOT prove>
```

The `Gap` line is mandatory. Work without a stated gap reads as overselling, and overselling is the
failure mode this skill exists to prevent.

### When you cannot judge

Say the rung and the gap, then name the cheapest path to a real judge:

- No test harness → write the smallest failing test.
- No staging → use local with production data shape.
- No access → name the credential or dataset needed and stop. Do not simulate the result.

## Pitfalls

- **Rung 1 as proof.** Reading the diff and reasoning about it is not evidence.
- **Confidence as proof.** Rung 0 is never acceptable in a completion claim.
- **Self-grading.** The maker reasoning as the judge is rung 1 at best.
- **Simulating a result.** A fabricated rung 4 is worse than an honest rung 1.
- **No gap line.** A claim without a stated gap reads as overselling.

## Verification

- The claim carries all four parts: claim, judge, result, gap.
- The judge number matches the proof actually run, and the command is quoted exactly.
- The gap names what the proof does not cover.
- On irreversible or security-sensitive work, the reviewer never saw the reasoning, only the diff.
