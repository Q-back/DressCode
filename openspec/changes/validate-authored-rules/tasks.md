# Tasks

## 1. Commit: Teach and exercise historical rule validation

Deliver the standalone skill, matching manual guidance and their regression tests together. Follow [the rule-authoring spec](specs/rule-authoring/spec.md) for behavior and [design.md](design.md) for the procedure.

- [x] 1.1 Add a failing recipe test in `dresscode/test_skill.py`. Use real temporary Git history to verify that both pinned patches use one baseline and show the intended changes without moving `HEAD`. Label it as a Git mechanics test, not proof of detection.
- [x] 1.2 Extend `dresscode/SKILL.md` with the optional historical review, neutral reviewer input, evidence criteria, escalation and report-only verdicts. Make the recipe test pass and inspect the export against the spec, including legitimate removal of applicability and rerunning both cases after a revision.
- [x] 1.3 Update `docs/manual.md` to explain that a rule can be added unvalidated and link to the bundled procedure. Verify it agrees with the skill and introduces no unsupported CLI flags or automatic validation claims.
- [x] 1.4 Add focused export checks that validation is optional, uses two fresh reviewers, requires both controls, keeps verdicts in the report without invoking the DressCode CLI, and escalates when an attempted review lacks usable history. Verify the existing authoring and exact-baseline examples, plain-Markdown export and installation-source pinning still pass with `uv run pytest dresscode/test_skill.py dresscode/test_scoped_workflow.py`.
- [x] 1.5 Run the full project checks: `uv run pytest`, `uv run ruff check .`, `uv run ruff format --check .` and `uv run ty check`. Inspect the cumulative diff and commit the working outcome. Complete review, any separately committed fixes and re-review under the active `AGENTS.md` Review effort policy and this repository's `AGENTS.md` hand-over requirements. Verify the final cumulative tests and required DressCode gate pass before hand-over; report any blocker without claiming completion.
