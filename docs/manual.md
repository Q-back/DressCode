# DressCode manual

Start with the [README](../README.md) for the concept, first question and typical
agent workflow. This manual covers command behaviour, configuration and operation.
Run `dresscode <command> --help` for flags. Every command accepts `--json`.
JSON output is one document on stdout; configuration, state and environment errors
use `{"status": "error", "error": "..."}` and exit `2`.

## Contents

- [Installation maintenance](#installation-maintenance)
- [Agent integration](#agent-integration)
- [Repository identity](#repository-identity)
- [Configuration](#configuration)
- [Author and list questions](#author-and-list-questions)
- [Trusted context evidence](#trusted-context-evidence)
- [Record and reset a review](#record-and-reset-a-review)
- [Gate hand-over and report the result](#gate-hand-over-and-report-the-result)
- [Inspect the current diff](#inspect-the-current-diff)
- [Review an exact commit](#review-an-exact-commit)
- [Exclusions](#exclusions)
- [Output and commit metadata](#output-and-commit-metadata)
- [Submodules](#submodules)
- [Development](#development)

## Installation maintenance

Ensure uv's tool binary directory is on your `PATH` (`uv tool update-shell` can set it up). After updating this checkout, rebuild and replace the installed tool:

```sh
uv tool install --force --refresh .
```

Without a tool installation, run from the checkout:

```sh
uv run dresscode --help
```

This version starts fresh commit-bound reviews. JSON consumers must use
`head_commit` instead of `fingerprint`. Old verdict, waiver and context files in
`$XDG_STATE_HOME/dresscode/runs/` stay untouched and cannot satisfy the new gate.
Counters, retirements and context trust are retained. Review again after upgrading.

**After downgrading, run `dresscode reset` with the older CLI for each relevant
repository, branch and baseline, then review again before relying on its gate.**
For versions without baseline support, reset each repository and branch. Older
binaries can otherwise reuse retained approvals.

## Agent integration

DressCode is a CLI over Git and a state store. It never launches agents, calls a
model or edits code. Your agent harness owns reviewer creation and skill activation.

Install the skill generated during [setup](../README.md#set-up-once) in a directory
supported by your harness. Add this instruction to the **target project's**
`AGENTS.md` or equivalent harness configuration:

```text
For code changes, run tests and commit before review. Have a fresh-context
reviewer inspect the final cumulative committed diff and answer the questions
with evidence, without seeing the sealed expectations or reveals. Test and
commit fixes before requesting another review. Require dresscode check to
pass and show dresscode report. Only waive a violation when an exception is
explicitly accepted.
For review-only tasks, record answers and report findings without editing code,
adding waivers or running dresscode check.
```

DressCode does not install Git hooks or block intermediate commits. The harness
must require the final check. A pass confirms that recorded answers satisfy the
configured questions for the reviewed commit; it cannot prove reviewer
independence or correctness. A clean checkout with no questions passes without
reviewing anything.

`dresscode --skill` prints a short, standalone `SKILL.md` to stdout and exits
successfully, even outside a Git repository. It covers setup, the review workflow,
and authoring useful rules. It reads no project configuration and changes nothing.
When installed-package metadata has a supported HTTPS or SSH Git source and
resolved commit, the export pins that source. SSH URLs use
`ssh://[user@]host[:port]/path`; usernames and explicit ports are preserved.
For example, `ssh://git@gitlab.example.com/team/DressCode.git` exports a
`git+ssh://git@gitlab.example.com/team/DressCode.git@<commit>` install source.
Authentication uses your SSH configuration and keys. HTTPS user information,
SSH passwords (including empty passwords), SCP-style sources such as
`git@host:path`, and metadata declaring a package subdirectory are unsupported.
For those or other unsupported metadata, export uses the official unpinned Git
command, which may not match the installed version. It never infers a pin from
the caller's checkout. The skill's review flow records verdicts and reports
findings; it does not edit reviewed code or grant waivers. The calling workflow
handles fixes and accepted exceptions.

## Repository identity

Run commands inside a Git work tree. Outside one, commands exit `2` with a clear error (or a JSON error with `--json`); help and `dresscode --skill` remain available anywhere.

Repositories are identified by their `origin` URL from the shared clone configuration (worktree-specific overrides do not change identity), after removing the scheme, credentials, trailing slash and `.git` suffix. For example, `git@example.com:team/repo.git` and `https://example.com/team/repo` both identify `example.com/team/repo`. With no origin, the identity is the real path of the main worktree. Linked worktrees share that identity, even without a remote. Discovering identity does not write configuration or state.

## Configuration

Configuration is optional and read from lowest to highest priority:

| Priority | Location |
|---|---|
| Global defaults | `$XDG_CONFIG_HOME/dresscode/config.toml` |
| Repository | `.dresscode/*.toml` in filename order, or `.dresscode.toml` if `.dresscode/` is absent |
| Private per-repository overrides | `$XDG_CONFIG_HOME/dresscode/repos/<encoded-repo-id>.toml` |

`XDG_CONFIG_HOME` defaults to `~/.config`. The private filename is the repository identity percent-encoded as one filename: `example.com/team/repo` becomes `example.com%2Fteam%2Frepo.toml`. Local-path fallback identities are encoded too, so private files cannot escape the configuration directory.

Higher layers replace scalar settings and lists; settings tables merge recursively. For example, private `merge_base_with = "origin/develop"` replaces repository `merge_base_with = "origin/main"`. Missing layers are ignored. Invalid TOML and invalid entries exit `2` with the source file named, including with `--json`.

Entries use TOML arrays of tables:

```toml
merge_base_with = "origin/main"

[[entries]]
id = "test-factory"
question = "Did you reuse an existing test factory?"
expects = true
reveal = "Prefer the existing factory over a hand-rolled mock."
```

`id` and `question` must be strings and `expects` must be boolean. Optional fields are `reveal` (string, default empty), `context` (shell-command string) and `enabled` (boolean, default true). Unknown entry keys are rejected. Entries merge by `id`: a higher layer can supply only the fields it overrides, preserving the rest. Setting `enabled = false` removes an entry from the effective list.

Context commands execute during `list`, subject to the trust policy below. Loading configuration alone does not execute commands.

## Author and list questions

From the target repository:

```sh
dresscode add test-factory \
  --question "Did you reuse an existing test factory?" \
  --expects true \
  --reveal "Prefer the existing factory over a hand-rolled mock."
# Commit the rule before listing; use the path printed by add.
git add -- .dresscode.toml
git commit -m "Add test factory review question"
dresscode list
dresscode list --json
dresscode retire test-factory --reason "now an ast-grep rule"
```

`add <id>` requires `--question` and `--expects true|false`. Optional flags are `--reveal`, `--context`, `--layer repo|private|global` (default `repo`) and `--json`. It appends a definition without dropping comments or unrelated TOML settings. With `.dresscode/`, it uses the last existing TOML file in filename order, or `rules.toml` if the directory is empty. Otherwise it writes `.dresscode.toml`. Global and private destinations are the files in the configuration table above. Layer precedence still applies to repeated IDs.

Historical validation is optional. You can add a rule and report it as
**unvalidated**. The bundled [historical validation procedure](../dresscode/SKILL.md#validate-a-rule-against-history)
(also printed by `dresscode --skill`) uses two independent reviews of pinned Git
patches. Record their verdicts in a separate validation report, not in DressCode's
review state. `dresscode add` does not run or record this validation.

`list` emits only enabled, non-retired entries as `id` and `question`, plus context evidence when configured, in both text and JSON. It never exposes `expects` or `reveal` and does not increment counters. An empty list is successful; `--json` includes `entries: []` alongside scope metadata. Reading an empty store creates no state files.

`retire <id> [--reason <text>]` removes an entry from future listings for this repository, across branches and linked worktrees. The reason is optional and defaults to empty. Retirement preserves the entry snapshot, reason and timestamp in `$XDG_STATE_HOME/dresscode/entries.sqlite3` (default state home: `~/.local/state`). Existing counters are kept, and configuration files are not modified. Unknown or already-retired IDs exit `2`.

The same SQLite store holds per-repository, per-entry counters: `asked`, `violated`, `n_a` and `last_violated`. Counter writes are independent of configuration permissions. Retirement history is readable in the `retired` table; its `entry` column contains the original entry as JSON. Each recorded answer increments `asked`; violations and `n-a` answers update their respective counters.

## Trusted context evidence

An entry can supply a read-only shell command as evidence:

```toml
[context]
timeout_seconds = 10

[[entries]]
id = "change-size"
question = "Are the added lines under 400?"
expects = true
reveal = "Keep changes small enough to review in one sitting."
context = "dresscode diff --numstat"
```

Commit the rule and inspect repository-local commands before allowing them to run:

```sh
dresscode trust
dresscode list
dresscode answer change-size --yes --evidence "Reviewed the listed totals."
dresscode report
```

`trust` approves the current repository-local TOML filenames and contents for
this checkout. Adding, removing, renaming or editing a layer file requires trust
again. Approval is stored under `$XDG_STATE_HOME/dresscode/trust/`, never in the
repository. Separate clones and linked worktrees need their own approval.
Commands inherited from private or global configuration are always trusted;
overriding only a question does not change the command's source layer.

`list` runs trusted commands through the shell from the repository root, even
when invoked in a subdirectory. Commands run with your permissions; DressCode
cannot enforce read-only behavior. Trust approves configuration, not the contents
of scripts it invokes. Use commands you understand and keep their dependencies
under review.

Context entries add `state`, `context_output` (trimmed stdout) and `error` to
`list --json`. Untrusted local commands run nothing and report
`context_untrusted`, naming `dresscode trust`. Non-zero exits and timeouts report
`context_failed`, including the exit code or timeout and the last 4 KiB of stderr.
The timeout defaults to 10 seconds; `context.timeout_seconds` must be a positive,
finite number. Timeout terminates the shell and its process group. Stdout keeps
its first 16 KiB, with `[truncated]` appended when more was emitted; capture uses
bounded memory. Listing succeeds while surfacing these per-entry blockers;
`check` exits `1` for them, even with an earlier passing or `n-a` answer.

`list` saves delivered context in global run state, tied to the reviewed
`head_commit` and command. If `HEAD` moves or the tree is dirty after the commands
finish, `list` exits `2` and saves none of that invocation's results. Previous
saved context stays intact. This is not a sandbox or a check for changes that
were fully undone before `list` finished.

For context entries, `answer` requires a successful current delivery; run `list`
again after changing the reviewed commit or command. A changed or removed command
also stales existing answers and waivers; relisting alone cannot renew them.
`answer` copies the delivered output and command into the verdict, rather than
rerunning the command. `report` shows the recorded
`context_output` beside the verdict in text and JSON. Neither `check` nor `report`
executes commands. Reset also clears delivered context.

## Record and reset a review

Test and commit the change before review. Give the listed question to a
fresh-context reviewer, then record its answer with non-empty evidence:

```sh
dresscode list
dresscode answer test-factory --yes --evidence "Reused the shared fixture."
dresscode answer python-only-rule --n-a --evidence "This change touches no Python."
```

Choose exactly one of `--yes`, `--no` or `--n-a`. The response gives the expected
answer and reveal only after the verdict and evidence have been saved. An `n-a`
answer still needs evidence and is treated as satisfied by the gate. Answering an
ID again replaces its current verdict and preserves the previous answer in run
history.

Run state is JSON in `$XDG_STATE_HOME/dresscode/runs/` (default:
`~/.local/state/dresscode/runs/`). Each repository, branch and resolved baseline commit has a separate run;
detached checkouts use `detached-<short-sha>`. Every answer records the full
`head_commit` and a timestamp. A different `HEAD` makes the answer stale, even
after an empty commit, a message-only amendment or a commit that changes only
excluded files. Returning to the exact saved commit restores freshness if the
run and review rules still match. `dresscode reset` clears current verdicts and
waivers without changing counters or history.

Successful review commands identify `base_commit`, `head_commit` and `run_key`
in JSON and show both commits in text. Equivalent default targets share a run
when their merge bases match. Review state cannot cross baselines.

## Gate hand-over and report the result

```sh
dresscode check
dresscode waive test-factory --reason "Existing setup cannot use the shared fixture."
dresscode check --json
dresscode check --strict
dresscode report
```

`check` requires a clean tree and a current matching or `n-a` verdict, or a
current waiver, for every enabled, non-retired entry. With no entries a clean
checkout passes. Its status is
`passed`, `passed-with-waivers`, or `failed`. For each blocker, it names the ID,
question, state (`unanswered`, `stale`, `context_untrusted`, `context_failed`, or `violated`) and the
next commands. `check --json` returns `status` and `entries`, each with `id`,
`question`, `state` and `commands`, plus `error` for context blockers, without
revealing sealed fields.

`waive <id> --reason <text>` requires a non-empty reason and a **current violating
verdict**. It cannot replace an unanswered, stale, matching or `n-a` answer.
The reason, timestamp and `head_commit` are stored in the run. A different `HEAD`
makes the waiver stale; re-answering removes it, and reset clears current waivers.
`check --strict` performs the same checks and additionally fails on waivers,
listing them instead of accepting a documented violation.

`report` shows overall status and added/removed lines, followed by separate rule
blocks. Each block starts with a separator and a `Rule: <id> [state]` heading.
Bold, colored headings and verdicts lead to a prominent Evidence label and
indented evidence. Question and Reveal stay visible with muted styling.
Matching answers and `n-a` keep a compact verdict; conflicting yes/no answers
add the expectation inline, such as `Verdict: no (expected yes)`.
A matching yes/no verdict stays green when stale; its `[stale]` state stays yellow.
Unanswered rules show `Verdict: unanswered` without sealed fields. Recorded
context and context errors stay in their rule's block. Waivers and their reasons
have a separate section, with stale waivers labeled. Separators, labels and
spacing preserve the grouping in redirected output, which has no ANSI colors.
`report --json` includes scope metadata, `status`, `diff`, `entries`, `waivers`
and `working_tree_dirty`. Reporting a blocked run still exits `0`. On a dirty
checkout, the report warns that local edits are not covered and sets overall
status to `failed`, while keeping committed counts and verdicts for `HEAD`.
If Git reports uncommitted changes to `.dresscode.toml` or `.dresscode/*.toml`,
`report` names the files and exits `2`. Commit or undo those changes first.
Use `check`, not `report`, to gate hand-over.

| Exit | Meaning |
|---|---|
| `0` | Success; for `check`, all entries pass or have accepted waivers |
| `1` | `check` needs action; strict mode also rejects waivers |
| `2` | Usage, configuration, state or environment error |

## Inspect the current diff

```sh
dresscode diff
dresscode diff --numstat
dresscode diff --json
```

By default, DressCode compares the full `HEAD` commit with the merge base of
`HEAD` and the resolved target. The diff is cumulative; commits added to the
base branch after your branch split are not part of it. Commands work from any
subdirectory and report paths relative to the repository root. Inspecting a diff
does not write repository files, the index or review state.

`diff`, `list`, `answer`, `waive` and `check` require a clean repository.
Staged, unstaged and non-ignored untracked paths cause exit `2`, even in excluded
paths or outside your current directory. Commit intended changes or otherwise
clean the tree before review. Ignored paths do not block it. Configuration
commands, `trust` and `reset` remain available while dirty. `report` also
remains available unless repository configuration files have local changes.

Base resolution uses the first available candidate:

```text
configured merge_base_with → origin/HEAD → local main → local master → root commit
```

A configured `merge_base_with` must resolve to a commit; an invalid value exits `2` rather than silently choosing another base. A repository with no commits also exits `2`. The output identifies the resolved merge-base commit as `base_commit`.

## Review an exact commit

`diff REF` is shorthand for `diff --base REF`. All seven review commands accept
`--base REF`: `diff`, `list`, `answer`, `waive`, `check`, `report` and `reset`.
An explicit ref selects its exact commit, including diverged or unrelated
history; it does not calculate a merge base or resolve the unused default target.
Branches, remote-tracking refs, lightweight/annotated tags, commit IDs and
single-commit expressions such as `HEAD~2` work. Git refname precedence applies;
use `refs/heads/name` or `refs/tags/name` to disambiguate collisions. Empty or
invalid refs, ambiguous abbreviated IDs, ranges and blob/tree IDs exit `2`.
Supplying both positional REF and `--base` also exits `2`. Revision errors under
`--json` emit one error document on stdout and leave stderr empty.

Pin a SHA across commands so a moving branch or tag cannot change the review:

```sh
dresscode diff HEAD~2 --numstat
BASE=$(git rev-parse HEAD~2)
dresscode list --base "$BASE" --json
dresscode answer test-factory --base "$BASE" --yes --evidence "Reused the shared fixture."
dresscode check --base "$BASE" --strict
dresscode report --base "$BASE"
dresscode reset --base "$BASE"
```

To accept a current violation, record the reviewer's violating verdict first,
then use `dresscode waive test-factory --base "$BASE" --reason "<reason>"`.
The ordinary gate accepts that waiver; `check --strict --base "$BASE"` rejects it.
Gate repair commands pin the resolved SHA too.

Selection priority is explicit REF, inherited `DRESSCODE_BASE_COMMIT`, then the
default merge base. Context subprocesses inherit the parent's already resolved
SHA; an explicit child ref can supply auxiliary evidence without changing the
parent scope. Inspection never changes the selector for later invocations.
Equivalent selectors share a run only when their baseline SHAs match. Different
baselines keep separate answers, history, context and waivers even at the same
`head_commit`. Reset clears only the selected run; counters remain shared.

## Exclusions

`diff.exclude` is a list of Git pathspecs applied to committed paths and counts.
An explicit list **replaces** the defaults; `exclude = []` includes everything
in the diff. Exclusions do not relax the clean-tree requirement. For example:

```toml
[diff]
exclude = ["*.lock", ":(glob)**/generated/**"]
```

The default pathspecs are:

| Category | Pathspecs |
|---|---|
| Lockfiles | `:(glob)**/*.lock`, `:(glob)**/*-lock.json`, `:(glob)**/npm-shrinkwrap.json`, `:(glob)**/go.sum`, `:(glob)**/packages.lock.json` |
| Vendored code | `:(glob)**/vendor/**` |
| Snapshots | `:(glob)**/snapshots/**`, `:(glob)**/__snapshots__/**` |
| Cassettes and fixtures | `:(glob)**/cassettes/**`, `:(glob)**/fixtures/**` |

## Output and commit metadata

Text output lists added lines, removed lines and each path, followed by totals.
`--numstat` omits the column header and sends the commit descriptions to stderr,
leaving tab-separated rows on stdout with totals last:

```text
2       0       src/new.py
2       0       TOTAL
```

Binary files use `-` for both counts and do not contribute to line totals. Paths containing tabs, newlines, quotes or backslashes are JSON-quoted so each file stays on one output line. Renames are shown as a deletion plus an addition, so moving unchanged content into scope still counts its added lines. Counts never subtract deletions from additions, and DressCode has no built-in size threshold.

`--json` emits `run_key`, `base_commit`, `head_commit`, `files` (`path`, `added`,
`removed`) and `totals` (`added`, `removed`). Binary file counts are `null`.
JSON takes precedence over `--numstat`; successful JSON leaves stderr empty.
An empty diff returns an empty file list and zero totals. Mode-only changes are
listed with zero line changes. Symlink counts compare link text, not targets.

## Submodules

The committed diff lists submodule Gitlink changes as pointer updates, whether or
not the submodule is initialized. It does not expand internal files or use Git's
submodule display setting.

Guarded review commands also reject local pointer changes and initialized
submodules with staged, unstaged or non-ignored untracked changes, including
in nested submodules. Exclusions and Git settings that hide changes do not
bypass the check. Clean the submodule and commit any intended pointer update in
the parent. DressCode does not modify submodules or block Git commits.

## Development

For contributor review and hand-over requirements, see [AGENTS.md](../AGENTS.md).

The development interpreter is pinned in `.python-version`. `uv` manages the environment and dependencies:

```sh
uv sync
uv run pytest
uv run ruff check .
uv run ruff format --check .
uv run ty check
```

For an editable tool installation, use `uv tool install --editable .` and keep
this checkout in place. Source edits take effect on the next invocation;
reinstall with `uv tool install --force --editable .` after changing dependencies
or entry points.

Tests live alongside the package modules. Each test gets temporary XDG config and state directories; Git tests use a real temporary repository, not the checkout. End-to-end tests invoke the CLI in separate processes and exercise reviews with and without waivers.

The optional development hooks run Ruff formatting, Ruff linting and `ty` only.
They use `uv run --locked` to create or sync each worktree's `.venv` from
`uv.lock` automatically, without changing the lockfile. Keep `uv` on your PATH:

```sh
uv run pre-commit install
uv run pre-commit run --all-files
```

These deterministic checks do not run `dresscode check` or require review answers
for intermediate commits. Installing these development hooks is optional and
separate from using DressCode as a hand-over gate.

GitHub Actions runs these checks on Ubuntu for every push and pull request, using the Python version in `.python-version` and locked dependencies from `uv.lock`. You can also start the `CI` workflow manually from the Actions tab. To block merges when checks fail, require `Python checks` in the branch protection rule or ruleset for your default branch.
