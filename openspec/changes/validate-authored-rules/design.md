# Design

## Context

`dresscode/SKILL.md` is packaged and exported by `dresscode --skill`. It already covers question writing and sealed review. `dresscode/test_skill.py` runs its examples through the real CLI; `dresscode/test_scoped_workflow.py` covers pinned baselines and separate review runs.

The CLI compares a selected baseline with committed `HEAD`. A historical checkout is not itself a review scope. Linked worktrees share repository identity, and configuration and counters can outlive individual reviews. That matters if the coordinator uses DressCode to record test verdicts.

The behavior contract is in [the rule-authoring spec](specs/rule-authoring/spec.md). See [proposal.md](proposal.md) for motivation and scope.

## Goals / Non-Goals

**Goals:** Offer reproducible blind validation without requiring it to add a rule. Separate evidence of rule quality from evidence that CLI recording works.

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

For each case, inspect the actual patch from `git diff "$BASE" "$CASE"` and read surrounding source from the pinned commits as needed. Ensure any scope exclusions do not hide the target. This path needs no checkout or DressCode state. The baseline is the starting point for both diffs, not a third review.

A corrected case can remove the rule's applicability, such as reverting an offending addition. A not-applicable verdict counts only with evidence of that removal, checked against the historical correction by the coordinator. An empty offending diff never proves detection.

Using only the fix commit's parent as the baseline often leaves the original mistake outside the diff. Using default branch comparisons can produce an empty diff. Neither is a substitute for inspecting the actual review scope.

### Isolate test answers if recording them with DressCode

Only use this setup if the coordinator chooses to record the reviewers' test verdicts with `dresscode answer`. Use clean disposable historical worktrees or clones, without moving the user's branch or stashing their changes. Give each case its own temporary `XDG_CONFIG_HOME` and `XDG_STATE_HOME` outside all reviewed trees. Keep these values consistent for that case's commands and context subprocesses. Use the same installed DressCode executable for both cases; do not select a version from the historical checkout.

Place the complete candidate in each case's temporary private layer. Choose a new rule ID absent from both historical configs so field-wise merging cannot inherit an old command or disabled flag. Inspect historical local TOML without executing it, then use private overrides to enable the candidate and disable unrelated entries. Verify the effective list contains exactly that candidate. This avoids changing historical files or adding rule configuration to the reviewed patch. Do not copy normal global/private settings, counters, retirements or trust into the test environment.

Inspect all candidate context commands and the historical scripts they invoke before listing. Private-layer commands execute without a trust prompt, so moving a command there is not a safety review. A malformed historical config, inaccessible evidence or a hidden target diff is a blocker to resolve explicitly, not a reason to change production settings.

Use `dresscode diff --base "$BASE" --json` to confirm the scope. It reports counts and paths, not the patch the reviewer needs. Verify `list --json` contains only the candidate. Pass the same explicit baseline SHA to `diff`, `list`, and `answer`; scope selection does not persist between commands. The coordinator alone runs `answer` because it reveals sealed information. No `dresscode check` is needed to record or judge the test verdicts.

### Judge the reviewers' evidence

| Case | Required result |
| --- | --- |
| Offending version | A verdict against the rule's expected answer, with evidence identifying the target mistake |
| Corrected version | A verdict matching the expected answer, or evidence that the correction removed applicability |

Command errors, stale or missing answers, unrelated failures, waivers and an absent candidate do not satisfy either control. A revised candidate requires two new reviewer contexts and, if recording with DressCode, clean case state. Do not tune recorded answers after seeing the reveal.

Report the complete candidate definition or its version, all three SHAs, reviewer separation, verdicts, evidence, any DressCode recording results and blockers. Save evidence outside the reviewed trees. Remove only resources created for the exercise, without forced cleanup of unexpected changes.

### Escalate when history cannot support the test

If an attempt lacks a usable historical pair, baseline or independent reviewers, explain what is missing and ask the user how to proceed. Keep the rule unvalidated without blocking its addition. Do not substitute generated cases or self-review, or claim that one control is enough.

### Test the instructions without faking behavioral proof

Extend `dresscode/test_skill.py`, reusing real Git and subprocess helpers. Test that the two pinned patches expose the intended changes without using DressCode state. Test the optional recording recipe with clearly scripted verdicts. Verify sealed delivery, the pinned scope, candidate-only configuration despite historical local rules, and untouched normal state. Keep new helpers local to the tests.

Generated repositories and scripted verdicts test the mechanics, not detection. Check that the exported skill preserves optional validation, independent review, both controls and escalation. Report real historical evidence separately from unit-test results.

## Risks / Trade-offs

- **One pair can be overfit.** Report the exact evidence, not general detection accuracy. Broader evaluation is outside this change.
- **Blindness is a workflow property, not an access-control guarantee.** Keep reviewer inputs narrow and exclude sealed files and prior transcripts; do not claim the CLI enforces independence.
- **Historical commands can execute unsafe code or leak outcome hints.** Inspect dependencies and outputs before delivering context; stop when safe evidence is unavailable.
- **Fresh reviewers cost time and may disagree.** Preserve their evidence, treat a failed control as failed validation and require new contexts after revising a candidate.

## Migration Plan

Release the updated bundled skill and manual together. Users re-export `dresscode --skill` through their normal skill installation process; no automatic edits to installed copies are needed. Existing rules and run files remain unchanged. Rolling back restores the earlier instructions without a data migration.
