# Alignment

## Behavior changes

### 1. Prove that the rule distinguishes the historical cases

- **[Validation before readiness](specs/rule-authoring/spec.md#requirement-both-behavioral-controls-are-required)**:
  require detection on the offending version and acceptance of the correction.
  - Was: the skill explained how to write and add a question without testing its detection.
  - The offending DressCode gate deliberately fails with the target violation.
  - Errors, missing answers, unrelated failures and waivers do not count.

- **[Pinned historical scope](specs/rule-authoring/spec.md#requirement-reproducible-historical-cases)** *(new)*:
  compare both historical versions with one baseline from before the offending change.
  - Record full commit IDs and inspect the actual patches.
  - The offending change must appear in the review diff. An empty diff gives the rule nothing to detect.

- **[Fix removes the code being checked](design.md#compare-two-historical-versions-against-one-baseline)** *(new, agent decision)*:
  a “not applicable” verdict counts as a pass only if evidence shows that the fix removed what the rule checks—for example, by reverting the offending code.
  - A “not applicable” answer alone does not prove the rule works.

### 2. Keep reviews independent and state disposable

- **[Blind case reviewers](specs/rule-authoring/spec.md#requirement-independent-blind-reviewers)** *(new)*:
  - One reviewer checks the version with the mistake. Another independently checks the corrected version. Each starts with a fresh context.
  - Neither reviewer is told which version they received or sees the expected results, the other review, the authoring transcript or the rule’s sealed fields.
  - The coordinator records each verdict unchanged, then compares it with the expected result.

- **[Isolated validation](specs/rule-authoring/spec.md#requirement-isolated-validation-environment)** *(new)*:
  use disposable checkouts and set `XDG_CONFIG_HOME` and `XDG_STATE_HOME` to separate temporary directories for each case.
  - Worktrees alone do not isolate DressCode data.
  - Keep the candidate active without letting unrelated rules determine the result.
  - Inspect context commands before execution, including implicitly trusted commands.

- **[Revised candidates](specs/rule-authoring/spec.md#scenario-a-candidate-is-revised-after-a-failed-control)** *(new, agent decision)*:
  rerun both controls with new reviewers and clean state after changing the candidate.
  - Do not rewrite a verdict merely to match its revealed expectation.

### 3. Report proof or escalate

- **[Missing evidence](specs/rule-authoring/spec.md#requirement-escalation-instead-of-invented-cases)** *(new)*:
  stop validation and ask the user when usable history or independent review is unavailable.
  - Keep the rule unvalidated while blocked.
  - Do not silently substitute generated examples or self-review.

- **[Validation report](specs/rule-authoring/spec.md#requirement-auditable-validation-report)** *(new)*:
  report the candidate, pinned scopes, reviewer separation, verdicts, evidence and blockers.
  - One successful pair is not a claim of general detection accuracy.

## Surprises / scope changes

- **[Instruction-level enforcement](proposal.md#impact)**:
  update the existing exported skill rather than add a CLI runner or stored validation flag.
  - `dresscode add` itself will not enforce this workflow.
  - Installed skill copies are not edited automatically.

- **[Test limits](design.md#test-the-instructions-without-faking-behavioral-proof)**:
  deterministic tests exercise real Git and CLI mechanics using clearly scripted verdicts.
  - Those tests do not replace the blind historical reviews required for a real rule.
