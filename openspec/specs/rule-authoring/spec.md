# rule-authoring Specification

## Purpose

Guide agents in writing useful DressCode review questions and offer independent reviews of real historical changes as an optional way to validate a rule.

## Requirements

### Requirement: Self-contained rule-authoring guidance

The exported DressCode skill SHALL instruct agents to write one concrete yes/no question with an explicit applicability boundary and enough visible criteria to answer without sealed fields. It SHALL distinguish rules needing project judgment from checks better enforced by deterministic tools, explain expectation polarity, and keep essential criteria out of the reveal.

#### Scenario: Author a question from a recurring mistake

- **WHEN** an agent uses the exported skill to turn a recurring mistake into a rule
- **THEN** the guidance covers the question, applicability, expected answer, corrective reveal and destination layer

### Requirement: Validation is optional

The skill SHALL let agents add rules without historical validation. A rule added without successful validation SHALL be reported as unvalidated.

#### Scenario: A rule is added without validation

- **WHEN** historical validation is skipped
- **THEN** the agent can add the rule and reports it as unvalidated

### Requirement: Reproducible historical cases

When validating a rule, the skill SHALL require historical offending and corrected versions and one pinned baseline from before the offending change. It SHALL require full commit IDs, actual scoped patches and enough surrounding code to judge the rule. The offending patch SHALL expose the target mistake; checking out a commit without a relevant comparison SHALL NOT count as validation.

#### Scenario: The initial comparison hides the mistake

- **WHEN** the initial comparison is empty or omits the offending change
- **THEN** the agent selects and pins a suitable earlier baseline instead of treating the empty comparison as a test
- **AND** it uses that same baseline throughout both case reviews

### Requirement: Independent blind reviewers

The skill SHALL require a separate fresh-context reviewer for each case. Reviewers SHALL receive neutral case instructions, the visible question and applicability criteria, the scoped patch and relevant code or approved context evidence, but not the authoring transcript, expected answer, reveal, case outcome label or the other review. The calling workflow SHALL arrange independence rather than claim the CLI verifies it.

#### Scenario: Reviewing the historical pair

- **WHEN** the calling workflow prepares the two case reviews
- **THEN** each reviewer starts without the rule author's conversation or the other case's verdict
- **AND** the workflow withholds sealed configuration and the expected result until that reviewer's verdict and evidence are recorded

### Requirement: Read-only historical validation

The workflow SHALL read the pinned commits without changing the user's checkout or invoking the DressCode CLI. It SHALL record validation verdicts in the validation report, not in DressCode review state.

#### Scenario: Validate without touching branch review history

- **WHEN** an agent validates a rule while the user has an active branch review
- **THEN** the agent uses the pinned patches and source directly
- **AND** the checkout, DressCode configuration and saved branch review remain unchanged by validation

### Requirement: Both behavioral controls are required

To report a rule as validated, the workflow SHALL compare the unchanged verdicts against the expected outcomes for the same rule version and the two pinned diffs. The offending verdict SHALL identify the target violation. The corrected verdict SHALL accept the correction or show that it removed the rule's applicability.

#### Scenario: Both cases behave as intended

- **WHEN** the offending case identifies the target violation and the corrected case accepts the correction
- **THEN** the agent reports the rule as validated

#### Scenario: The offending case lacks a supported violation

- **WHEN** the offending verdict is missing, lacks evidence or flags a different mistake
- **THEN** the agent does not count the case as detection of the target mistake

#### Scenario: A corrected case is marked not applicable without evidence

- **WHEN** the reviewer marks the corrected case not applicable without showing that the fix removed what the rule checks
- **THEN** the agent does not count it as a successful corrected-case control

#### Scenario: A candidate is revised after a failed control

- **WHEN** the agent changes the question, expectation, reveal or context after inspecting a validation result
- **THEN** it validates the revised candidate on both cases using new reviewer contexts
- **AND** it does not rewrite an earlier verdict merely to match the revealed expectation

### Requirement: Escalation instead of invented cases

If validation is attempted, the skill SHALL require the agent to stop validation and ask the user when it cannot identify or access a usable historical pair and baseline. It SHALL report what is missing and leave the rule unvalidated. It SHALL NOT silently create a synthetic substitute, reuse the author's context as an independent review or claim success when a required reviewer is unavailable.

#### Scenario: No usable historical pair exists

- **WHEN** the agent cannot find a historical offending version and its corrected counterpart with a suitable review baseline
- **THEN** it asks the user for suitable refs or an explicit decision on how to proceed
- **AND** the rule remains unvalidated while that decision is pending

#### Scenario: Independent review cannot run

- **WHEN** the harness cannot provide the required fresh-context reviewers
- **THEN** the agent reports the blocker to the user instead of substituting self-review

### Requirement: Auditable validation report

The skill SHALL require a report naming the rule version or complete definition, pinned baseline and case commits, reviewer separation, per-case verdicts and evidence, and remaining blockers. It SHALL distinguish both controls passing from a failed or blocked attempt and from automated tests of the skill.

#### Scenario: Report a completed validation

- **WHEN** the agent hands over a newly validated rule
- **THEN** the report lets the user reproduce the scopes and inspect why each case met its expected outcome
- **AND** it does not present one historical pair as proof of general detection accuracy
