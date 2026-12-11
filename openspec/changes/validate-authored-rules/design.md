# Design

## Context

`dresscode/SKILL.md` is packaged and exported by `dresscode --skill`. It already covers question writing and sealed review. `dresscode/test_skill.py` runs its examples through the real CLI; `dresscode/test_scoped_workflow.py` covers pinned baselines and separate review runs.

The CLI compares a selected baseline with the checked-out `HEAD`. Git can compare two historical commits directly, so validation does not need a checkout or a DressCode review run.

The behavior contract is in [the rule-authoring spec](specs/rule-authoring/spec.md). See [proposal.md](proposal.md) for motivation and scope.

## Goals / Non-Goals

**Goals:** Offer reproducible blind validation without requiring it to add a rule. Keep validation verdicts separate from branch review history.

**Non-Goals:** Add automatic reviewer launch, enforce validation inside `add`, or create a stored `validated` flag. The calling workflow owns validation status and reports it to the user.

## Decisions

### Extend the existing standalone skill

Keep the workflow in the skill's rule-authoring section, alongside the existing question-writing guidance. Add a short manual entry pointing to the same procedure. Preserve the current authoring and exact-baseline examples and the `--skill` installation-source rendering.

A separate skill would split discovery and export without adding a new execution capability. Essential safety and acceptance instructions must remain available in the exported skill without reading the manual.

### Separate the coordinator from the case reviewers

If validation is skipped, add the rule and report it as unvalidated. Otherwise, the rule author acts as coordinator. It knows the complete candidate definition and expected outcomes, prepares inputs, and arranges two fresh reviewers through the available harness. Each reviewer receives only a neutral request, the question and visible applicability criteria, the scoped patch and relevant source or inspected context output. Use neutral case names; do not supply bug descriptions, fixing commit messages, authoring transcripts, the sealed fields or expected outcomes.

Reviewers return a yes/no/not-applicable verdict and concrete evidence. The coordinator records both judgments unchanged in the validation report, then compares them with the expected outcomes. Reviewers do not edit the historical source. If independent contexts are unavailable, escalate rather than self-review.

### Compare two historical versions against one baseline

Resolve the offending commit, corrected commit and a baseline before the offending change to full SHAs. Confirm from the source that the first contains the mistake and the second corrects it.

For each case, inspect the actual patch from `git diff "$BASE" "$CASE"` and read surrounding source from the pinned commits as needed. Ensure any scope exclusions do not hide the target. The baseline is the starting point for both diffs, not a third review. If the question needs more than source, use inspected context evidence tied to the pinned version rather than running historical project commands.

A corrected case can remove the rule's applicability, such as reverting an offending addition. A not-applicable verdict counts only with evidence of that removal, checked against the historical correction by the coordinator. An empty offending diff never proves detection.

Using only the fix commit's parent as the baseline often leaves the original mistake outside the diff. Using default branch comparisons can produce an empty diff. Neither is a substitute for inspecting the actual review scope.

### Judge the reviewers' evidence

| Case | Required result |
| --- | --- |
| Offending version | A verdict against the rule's expected answer, with evidence identifying the target mistake |
| Corrected version | A verdict matching the expected answer, or evidence that the correction removed applicability |

A missing verdict, missing evidence or an unrelated finding does not satisfy either control. Rerun both cases with fresh reviewers after changing the candidate. Do not rewrite a reviewer's verdict to match the expected answer.

Report the candidate version or definition, all three SHAs, reviewer separation, verdicts, evidence and blockers. Keep this report separate from DressCode review state.

### Escalate when history cannot support the test

If an attempt lacks a usable historical pair, baseline or independent reviewers, explain what is missing and ask the user how to proceed. Keep the rule unvalidated without blocking its addition. Do not substitute generated cases or self-review, or claim that one control is enough.

### Test the instructions without faking behavioral proof

Extend `dresscode/test_skill.py`, reusing real Git and subprocess helpers. Verify that both patches use the same baseline and show the intended changes without moving `HEAD`. Check that the exported skill preserves optional validation, independent review, both controls and escalation. A synthetic Git history tests the recipe, not whether a reviewer can detect a real mistake.

## Risks / Trade-offs

- **One pair can be overfit.** Report the exact evidence, not general detection accuracy. Broader evaluation is outside this change.
- **Blindness is a workflow property, not an access-control guarantee.** Keep reviewer inputs narrow and exclude sealed files and prior transcripts; do not claim the CLI enforces independence.
- **Extra context can leak the expected outcome.** Inspect it before delivery; report a blocker if there is not enough safe, neutral evidence.
- **Fresh reviewers cost time and may disagree.** Preserve their evidence, treat a failed control as failed validation and require new contexts after revising a candidate.

## Migration Plan

Release the updated bundled skill and manual together. Users re-export `dresscode --skill` through their normal skill installation process; no automatic edits to installed copies are needed. Existing rules and run files remain unchanged. Rolling back restores the earlier instructions without a data migration.
