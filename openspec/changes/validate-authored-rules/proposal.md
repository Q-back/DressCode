# Proposal

## Why

A well-formed review question can still miss the mistake it was written to catch. The exported DressCode skill must teach agents to prove that a new rule detects a real offending change and accepts its corrected version before calling the rule validated.

## What Changes

- Let agents add a rule without validation and report it as unvalidated.
- Offer a blind review of the offending and corrected historical cases against one pinned baseline. Use a separate fresh reviewer for each case and require evidence that the rule catches the mistake and accepts the correction.
- Let reviewers judge the pinned patches directly, without `dresscode check`. When recording test verdicts with `dresscode answer`, isolate DressCode configuration and state from normal reviews.
- Report blockers when attempted validation lacks usable history or independent reviewers. Do not silently substitute invented examples or report the rule as validated.
- Test the Git and optional DressCode recording steps without claiming that scripted verdicts prove detection.

## Capabilities

### New Capabilities

- `rule-authoring`: Instructions for writing review questions, validating them through blind historical comparisons, and reporting validation or blockers.

### Modified Capabilities

None. Existing review, baseline, configuration and gate behavior is reused without changing its CLI contracts.

## Impact

- Update `dresscode/SKILL.md`, the source exported by `dresscode --skill`.
- Update the authoring guidance in `docs/manual.md`.
- Extend `dresscode/test_skill.py` and related workflow tests as needed to exercise pinned Git comparisons and optional recording with isolated XDG directories.
- No new CLI command, agent runner, package dependency or persistent validation record. The calling agent or harness arranges the reviewers and reports the evidence.
- Do not edit installed skill copies outside this repository.
