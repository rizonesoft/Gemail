---
schema_version: 1
id: runner-wiring
domain: 00-workspace
status: draft
title: "TODO-03 -- Runner Wiring and the First Green Push"
depends_on: []
---

# TODO-03 -- Runner Wiring and the First Green Push

> **Goal:** The plan polices itself on every clone and every push, and the machinery a section run leans on is proven before the first stamp depends on it: the commit hook refuses a broken staged tree, every review slot has answered a probe, the claims ratchet sits at what the tree measures, and the first push after the gates land comes back green from both `plan-gates` and `build`.

> [!IMPORTANT]
> **Current state (verified 2026-09-27):** The TODO tooling under `scripts/`, the skills under `.claude/skills/`, `.conclave/panel.toml`, `tools/githooks/pre-commit`, `tools/provision.ps1`, and `.github/workflows/plan.yml` were ported from Photon on 2026-09-27 and are untracked (`git status` lists them as `??`). `git ls-files -s tools/githooks/pre-commit` prints nothing, so the hook has no index mode and no clone runs it; `git config core.hooksPath` is unset on this clone. `git check-attr eol -- tools/githooks/pre-commit` already prints `eol: lf`. `python scripts/panel_slots.py validate` prints `panel slots ok: writer claude-opus-5-5 (claude), 7 slots, 7 registered models`, the slots being `bulk`, `signoff`, `depth`, `plan-primary`, `stamp-check`, `independent`, and `arch-primary`; `codex --version` prints `codex-cli 0.157.0` and `codex login status` prints `Logged in using ChatGPT`, but no review round has run in this repository and `docs/reviews/run-records.md` records none. `scripts/todo-claims.py` sets `COVERAGE_FLOOR = 1`, the value carried from Photon's port.
<!-- claim: exists tools/githooks/pre-commit -->
<!-- claim: exists .conclave/panel.toml -->
<!-- claim: count "^COVERAGE_FLOOR = 1$" scripts/todo-claims.py = 1 -->
<!-- claim: count "No runs are recorded yet" docs/reviews/run-records.md = 1 -->
<!-- claim: exists .github/workflows/plan.yml -->

## Inputs

- [`tools/githooks/pre-commit`](../../tools/githooks/pre-commit) -- the hook §1 wires in; it validates the staged tree in a temp checkout
- [`tools/provision.ps1`](../../tools/provision.ps1) -- its `hooks` leg sets `core.hooksPath` (§1)
- [`.conclave/panel.toml`](../../.conclave/panel.toml) and [`scripts/panel_slots.py`](../../scripts/panel_slots.py) -- the review panel §2 proves
- [`docs/reviews/run-records.md`](../../docs/reviews/run-records.md) and [`scripts/todo-runs.py`](../../scripts/todo-runs.py) -- where §2 records the probe
- [`scripts/todo-claims.py`](../../scripts/todo-claims.py) -- `COVERAGE_FLOOR`, which §3 raises
- [`.github/workflows/plan.yml`](../../.github/workflows/plan.yml) -- the `plan-gates` workflow §4 reads back
- [`scripts/review_prompt.py`](../../scripts/review_prompt.py) -- `ci-wait`, the read-back command §4 uses
- -> XREF: D00 T02 §4 -- creates the `build` workflow §4 reads back
- -> XREF: D99 T01 §4 -- the operator signs in the codex CLI when §2 finds it signed out

## Outcome

- `git ls-files -s tools/githooks/pre-commit` prints mode `100755`, and a provisioned clone refuses a commit whose staged tree fails `python scripts/todo-graph.py validate`.
- Every slot in `.conclave/panel.toml` has run once against a planted-typo probe, and the probe is recorded in `docs/reviews/run-records.md` with `python scripts/todo-runs.py --check` exiting 0.
- `COVERAGE_FLOOR` equals the number of `Current state` blocks carrying a claim on the day §3 ships.
- The first push after `D00 T02 §4` has a green `plan-gates` run and a green `build` run for the same sha, quoted by URL in `docs/dev/ci.md`.

**Adjacency:** all=not-applicable (repository plumbing: the commit hook, the review panel, the claims ratchet, and CI read-back, with no user-facing records, settings, documents, or reversible user actions)

## Implementation Order

| Order | Section | Deliverable                          | Depends On     | Status |
| :---: | :-----: | ------------------------------------ | -------------- | :----: |
|   1   |   §1    | Wire the TODO gate into every clone  | --             |  [ ]   |
|   2   |   §2    | Prove the review panel end to end    | --             |  [ ]   |
|   3   |   §3    | Raise the claims coverage floor      | --             |  [ ]   |
|   4   |   §4    | First push read back green           | §1, D00 T02 §4 |  [ ]   |
|   5   |   §5    | Three-pass pin and stamp/validate lens gate | §1, §2 |  [ ]   |

---

## 1. Wire the TODO Gate into Every Clone


**Surface:** no

The hook is the only gate that runs before a commit exists, so a tree that fails `validate` never reaches the remote. It must stay a POSIX shell script with LF endings and index mode `100755`, because Git for Windows runs hooks under its own `sh` and does not keep the executable bit from the working tree.

- [ ] Stage `tools/githooks/pre-commit` and record it executable with `git update-index --add --chmod=+x tools/githooks/pre-commit`. Done when: `git ls-files -s tools/githooks/pre-commit` prints mode `100755`. Cheaper substitute: relying on the working-tree file mode, which Windows does not keep.
- [ ] Confirm `.gitattributes` pins `tools/githooks/**` to `eol=lf`. Done when: `git check-attr eol -- tools/githooks/pre-commit` prints `eol: lf` and `git show :tools/githooks/pre-commit | grep -c $'\r'` prints `0`.
- [ ] Run `pwsh tools/provision.ps1` so its `hooks` leg sets `git config core.hooksPath tools/githooks`. Done when: `git config core.hooksPath` prints `tools/githooks` and `pwsh tools/provision.ps1 -Verify` reports `ok` for `hooks`.
- [ ] Prove the refusal: stage a scratch edit to `todo/00-workspace/TODO-03-runner-wiring.md` that changes the §4 Depends On cell to `T07 §3` and run `git commit`. Done when: the commit exits non-zero with `pre-commit: todo-graph validate is red on the staged tree` after the validator's `does not resolve` FATAL, and the same commit succeeds once the edit is reverted; both outputs are quoted in the commit body.
- [ ] Commit: `"workspace: wire the TODO gate into every clone"`

**Test checkpoint:** `git ls-files -s tools/githooks/pre-commit` prints `100755`; `git check-attr eol -- tools/githooks/pre-commit` prints `eol: lf`; in this provisioned clone a staged unresolvable Depends On edge makes `git commit` exit non-zero with the hook's message, and the restored edge commits. Cheaper substitute that fails: running `validate` by hand before commits, which leaves `core.hooksPath` unset and lets the broken-edge commit through.

## 2. Prove the Review Panel End to End


**Surface:** no

Every section ships through `review-todo-section`, which runs review slots from `.conclave/panel.toml` through `python scripts/panel_slots.py exec <slot>`. There are no fallback slots: a slot that cannot run parks the campaign. Discovering that on the first real stamp wastes a whole section's context, so this section runs each slot once against a probe first. The slots run through the `codex` CLI, which must be signed in; signing in is the operator's (`D99 T01 §4`), so this section checks first and stops rather than trying to sign in.

- [ ] Run `codex login status`. Done when: it prints a signed-in line (on 2026-09-27: `Logged in using ChatGPT`); if it does not, stop this section, name `D99 T01 §4` as the blocker in the run file, and do not write `Started:`.
- [ ] Run `python scripts/panel_slots.py validate` and `python scripts/panel_slots.py show`. Done when: `validate` prints `panel slots ok` with the writer and slot counts, and the `show` table is quoted in the commit body.
- [ ] Build the probe in a scratch worktree under `build/panel-probe/` (`git worktree add build/panel-probe/wt HEAD`): one commit that plants a typo (`teh`) in `README.md`. Done when: `git -C build/panel-probe/wt log -1 --stat` shows the one-line change.
- [ ] For each slot (`bulk`, `signoff`, `depth`, `plan-primary`, `stamp-check`, `independent`, `arch-primary`), run `python scripts/panel_slots.py exec <slot>` against the probe commit, capturing stdout to `build/panel-probe/<slot>.txt` and the resolved-pin first stderr line beside it. Done when: every slot's output names the planted typo, or the failing slot is named with its error text.
- [ ] Record the probe in `docs/reviews/run-records.md` (date, slot names, the resolved pin per slot, `codex --version`, and whether each named the typo), in the format its header specifies. Done when: `python scripts/todo-runs.py --check` exits 0 with the record present.
- [ ] File any failing slot through `add-todo` as a new section of this file, with the error quoted, and name it in this section's stamp. Done when: no slot failure is left only in `build/`.
- [ ] Commit: `"workspace: prove every review slot against a probe"`

**Test checkpoint:** `python scripts/panel_slots.py validate` exits 0; each `build/panel-probe/<slot>.txt` names the planted `teh`; `python scripts/todo-runs.py --check` exits 0 with the probe record in `docs/reviews/run-records.md`. Cheaper substitute that fails: `validate` alone, which checks the table's shape and never starts a reviewer, so a signed-out or retired model passes it.

## 3. Raise the Claims Coverage Floor


**Surface:** no

`COVERAGE_FLOOR` in `scripts/todo-claims.py` is a ratchet: coverage may rise, never fall. It was carried from Photon at 1; the Gemail tree authored on 2026-09-27 carries a claim in every `Current state` block, so the floor must rise to what is measured or the ratchet protects nothing.

- [ ] Run `python scripts/todo-claims.py --coverage` and read the covered-block count `N`. Done when: `N` and the total are quoted in the commit body.
- [ ] Set `COVERAGE_FLOOR = N` in `scripts/todo-claims.py` and extend the comment above it with the date and the measurement, keeping its "measured, not wished" wording. Done when: `python scripts/todo-claims.py` prints `floor N` and exits 0.
- [ ] Run `python scripts/todo-claims.py --self-test`. Done when: it reports `0 failed`.
- [ ] Commit: `"workspace: raise the claims coverage floor to the measured value"`

**Test checkpoint:** `python scripts/todo-claims.py` exits 0 and prints `coverage N/N, floor N`; deleting the claim lines from one TODO's `Current state` block in a scratch copy of the tree makes it exit 1 naming coverage below the floor. Cheaper substitute that fails: leaving the floor at 1, which the scratch deletion does not trip.

## 4. First Push Read Back Green


**Surface:** no

Two workflows guard `main` once `D00 T02 §4` lands: `plan-gates` (`.github/workflows/plan.yml`: the TODO self-test, `validate`, the plan projection, the hook integrity, and the campaign guard) and `build` (the product gates). Neither has run on GitHub yet. A workflow nobody has seen green is a guess, so the first push is read back rather than assumed.

**Needs:** Node.js (build/test)

- [ ] Before pushing, capture the remote head: `BEFORE=$(git ls-remote origin refs/heads/main | cut -f1)`. Done when: `$BEFORE` is a 40-character sha, quoted in the run file.
- [ ] Push `main` with the ported tooling, the gates, and this file committed. Done when: `git status -sb` shows `main` level with `origin/main`.
- [ ] Read back `plan-gates`: `python scripts/review_prompt.py ci-wait <SHA> --since $BEFORE`. Done when: it reports the run green for the pushed sha; a failure is repaired in this section and re-pushed, never waited on.
- [ ] Read back `build`: `python scripts/review_prompt.py ci-wait <SHA> --since $BEFORE --workflow build --workflow-path .github/workflows/build.yml`. Done when: it reports the run green for the same sha.
- [ ] Create `docs/dev/ci.md` with a table of the two workflows (name, file, trigger, what it runs) and the first recorded green run of each (URL, sha, date). Done when: the table cites both run URLs.
- [ ] Commit: `"workspace: record the first green CI runs"`

**Test checkpoint:** `gh run list --workflow plan.yml --limit 1 --json conclusion,headSha` and `gh run list --workflow build.yml --limit 1 --json conclusion,headSha` both return `success` with `headSha` equal to `git rev-parse HEAD` at the pushed commit, and `docs/dev/ci.md` cites both run URLs. Cheaper substitute that fails: a local `pwsh scripts/check-all.ps1`, which proves this machine and not the runner, and cannot show the campaign-guard job on `windows-2025`.

## 5. Three-Pass Pin and Stamp/Validate Lens Gate

**Filed 2026-11-25** from `Conclave-SDK` `D00 T03 §12`. Gemail's custom `scripts/todo-graph.py` has no `stamp` subcommand and its `validate` check does not replay a pin's lens schedule over a section's changed files, so a writer following `.claude/skills/review-todo-section/SKILL.md` (writing `> **Verified:**`, flipping `[x]`, and running `plan --sync` + `validate`) can complete a section whose review omitted `LENS design:`. Gemail also currently uses `.conclave/panel.toml` (7 slots read by `scripts/panel_slots.py`) instead of `.conclave/reviewers.toml`.

**Pin decision (selected 2026-11-25):** adopt `.conclave/reviewers.toml` with `claude` and `agy` both routed to Astra (`gpt-6.2-astra` via `codex`) on three-pass (`plan`/`round`/`completion`/`reconciliation`), replacing `.conclave/panel.toml` so both review dispatch and `todo-graph.py` stamp/validate replay read one authoritative schedule via `review_pin.py`. **Alternative considered and rejected:** a custom bridge translating `.conclave/panel.toml`'s 7 slots (`bulk`, `signoff`, `depth`, `plan-primary`, `stamp-check`, `independent`, `arch-primary`) into a synthetic three-pass schedule. **Cost comparison:** Option A (selected) has a one-time migration cost across the 11 files referencing `.conclave/panel.toml` (`AGENTS.md`, `docs/reviews/run-records.md`, `scripts/panel_slots.py`, `scripts/review_prompt.py`, `scripts/todo-runs.py`, `.claude/skills/process-todo-section/SKILL.md`, `.claude/skills/review-todo-section/SKILL.md`, `.agents/skills/process-todo-section/SKILL.md`, `.agents/skills/review-todo-section/SKILL.md`, `todo/00-workspace/TODO-03-runner-wiring.md`, and `todo/99-manual/TODO-01-operator-setup.md`), after which dispatch and replay share one standard evaluator; Option B (rejected) avoids touching `.conclave/panel.toml` initially but permanently maintains a Gemail-only translator where dispatch and replay can drift whenever lenses or conditional path rules change.

**Surface:** no

**Build order:**

1. Before this section's plan review starts, land the prerequisite three-pass cutover commit installing `.conclave/reviewers.toml` (routing `claude` and `agy` to Astra on three-pass with `[[schedule.conditional]]` design-by-path rules), `scripts/review_pin.py`, `scripts/review-prompt.py`, and `scripts/review-dispatch.py`, AND switching BOTH `.{claude,agents}/skills/process-todo-section/SKILL.md` (to run plan review via `review-dispatch.py --kind plan` BEFORE implementation starts, rather than handing off after build) AND `.{claude,agents}/skills/review-todo-section/SKILL.md` (from `panel_slots.py exec plan-primary` to `review-dispatch.py --kind plan` in three-pass order) so `§5`'s own plan review runs before implementation and records a plan candidate strictly preceding `§5`'s implementation commits; pin only pre-cutover panel-stamped sections (such as `§1` and `§2`) shrink-only in `todo/.stamp-baseline`, never `§5`. Done when: `§5`'s plan candidate carries `.conclave/reviewers.toml`, `python scripts/review_pin.py --check --all` passes, and `.{claude,agents}/skills/{process-todo-section,review-todo-section}/SKILL.md` run `review-dispatch.py --kind plan` before implementation rather than `panel_slots.py` after build.
2. Finish migrating the remaining panel consumers to `.conclave/reviewers.toml`, add `scripts/todo-graph.py stamp <ref>`, and enforce lens/receipt replay inside `scripts/todo-graph.py validate` for `§5` and every post-cutover section. Done when: `self-test` drives the full transition starting from the pre-cutover baseline through the switched `process-todo-section` workflow, proves `§5`'s recorded plan candidate strictly precedes `§5`'s implementation commits so `§5`'s own changed paths fall inside `plan_candidate..pass_candidate`, proves `stamp` and `validate` replay cleanly for `§5`, and refuses any subsequent section missing a required lens.

- [ ] Land the prerequisite cutover commit BEFORE `§5`'s plan review starts: install `.conclave/reviewers.toml` (routing `claude` and `agy` to Astra on three-pass with `[[schedule.conditional]]` design-by-path rules), `scripts/review_pin.py`, `scripts/review-prompt.py`, and `scripts/review-dispatch.py`, and switch BOTH `.{claude,agents}/skills/process-todo-section/SKILL.md` (so plan review runs BEFORE implementation rather than after build) AND `.{claude,agents}/skills/review-todo-section/SKILL.md` (from `panel_slots.py exec plan-primary` to `review-dispatch.py --kind plan`) so `§5`'s own plan review runs before `§5`'s implementation under `.conclave/reviewers.toml`; then finish migrating the remaining panel consumers (`AGENTS.md`, `docs/reviews/run-records.md`, `scripts/panel_slots.py`, `scripts/review_prompt.py`, `scripts/todo-runs.py`, `todo/00-workspace/TODO-03-runner-wiring.md`, `todo/99-manual/TODO-01-operator-setup.md`) so every pass and stamp replay reads the same authoritative `.conclave/reviewers.toml` schedule. Done when: `python scripts/review_pin.py --check --all` passes on `§5`'s plan candidate, `.{claude,agents}/skills/{process-todo-section,review-todo-section}/SKILL.md` invoke `review-dispatch.py --kind plan` before implementation with no `panel_slots.py` plan-review call, and dispatch + replay evaluate identical lenses for `plan`, `round`, `completion`, and `reconciliation`.
- [ ] Add `scripts/todo-graph.py stamp <ref>` and enforce the same lens/receipt replay inside `scripts/todo-graph.py validate` (Gemail's actual completion path run by `review-todo-section`, `tools/githooks/pre-commit`, and `.github/workflows/plan.yml`), pinning only pre-cutover panel-stamped refs (such as `§1` and `§2` stamped before `§5`) shrink-only in `todo/.stamp-baseline` so neither `§5` nor any later section can bypass enforcement by hand-writing `> **Verified:**` and `[x]`. Done when: `§5` itself stamps and re-validates from its findings produced by the switched `process-todo-section` / `review-dispatch.py` entry point while any post-cutover stamped section missing a required lens makes both `stamp` and `validate` exit non-zero naming the missing lens. Cheaper substitute: an optional `stamp` helper that `validate` does not enforce, exempting `§5` itself in `todo/.stamp-baseline`, or running plan review after implementation so `§5`'s own edits fall outside `plan_candidate..pass_candidate`.
- [ ] Bind replay evidence to the section and reviewed pass: read the initiating `.conclave/reviewers.toml` committed at the plan review's candidate (already present before `§5`'s plan review), derive the changed paths across the full range from the plan candidate through each pass's candidate (not only the final commit), evaluate required lenses per pass, and refuse any missing `LENS <name>:` line on that pass. Done when: `self-test` proves a `Surface: no` section touching a UI/design path in an early commit and only docs in the final commit is refused when `LENS design:` is missing from `round`, refused when `LENS design:` is missing from `reconciliation`, and accepted when `LENS design:` is present or when only non-design paths changed.
- [ ] Commit: `"workspace: adopt three-pass reviewers.toml and enforce pin lens replay in stamp and validate"`

**Test checkpoint:** `python scripts/todo-graph.py self-test` passes with fixtures driving the full transition and actual completion path (`stamp` and `validate`): (1) starting from pre-cutover panel-stamped refs (`§1`/`§2`) pinned shrink-only in `todo/.stamp-baseline`, the switched `process-todo-section` workflow runs `review-dispatch.py --kind plan` reading `.conclave/reviewers.toml` (not `panel_slots.py`) BEFORE `§5`'s implementation commits so `§5`'s recorded plan candidate strictly precedes `§5`'s implementation and `§5`'s own changed paths fall inside `plan_candidate..pass_candidate`, and `stamp` and `validate` replay and accept `§5`'s resulting findings cleanly, (2) a subsequent `Surface: no` section touching a configured design path in an early commit is refused when `LENS design:` is absent from `round`, (3) refused when `LENS design:` is absent from `reconciliation`, (4) accepted when all required lenses are present, (5) accepted when only non-design paths changed, (6) a hand-written `Verified:` + `[x]` missing a required lens is refused by `validate`, and (7) adding any new ref to `todo/.stamp-baseline` is refused; `python scripts/review_pin.py --check --all`, `python scripts/todo-graph.py validate`, and `plan --check` exit 0 on the live tree.

## Verification

- [ ] `pwsh scripts/check-all.ps1` -- exits 0 with every gate `PASS`
- [ ] `python scripts/panel_slots.py validate` and `python scripts/todo-runs.py --check` exit 0
- [ ] The latest `plan-gates` and `build` runs on `main` are green for the same sha
