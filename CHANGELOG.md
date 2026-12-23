# Changelog — panoply

`reuse-first.md` step 2 names the gbrain code index (2026-12-11, card `reuse-code-across-platforms` V3): on the 10 Ton VPS the four repos are gbrain code sources, so `gbrain code-def <symbol> --all-sources` and `gbrain search "<what it does>" --source code-<repo>` find existing code before anyone writes new.

`design-system.md` gains "Shared design system — when the organisation has one, it wins" (2026-11-24): a
project inside an organisation with a shared design system replaces this module with the organisation's rule,
uses its tokens and components only, ships every theme, starts mock-ups from its design-tool library, and
proposes missing or wrong parts upstream instead of patching locally. No new placeholder.

Rule module `reuse-first.md` (Dustin, 2026-11-20, card `reuse-code-across-platforms` V1): before building, check dev-kit's `docs/agents/reuse-catalog.md` and search the sibling 10 Ton repos for an existing implementation; port or extract it and name the source under the PR's `## Patterns reused`, or write `none found`.

Queue fragments (Dustin, 2026-11-20). One shared `docs/agents/in-progress.md` table, edited by every PR,
left every other open PR conflicting after each merge (dev-kit: 5 of 8 open PRs blocked by it alone). The
queue is now one file per task, `docs/agents/in-progress.d/<slug>.md`: `key: value` front matter
(`order`, `item`, `status`, `plan`, `area`, `initiative`, `id`, `section` …) and the Notes as body. A PR
adds, edits or deletes only its own task's file, so two PRs that each change a queue item merge in
either order. New `scripts/queue.sh`: `render` prints the queue as the same ordered table (built on read,
never committed), `list` gives drivers one line per task, `check --since <base>` (new CI template step
"Queue fragments") refuses a bad fragment and, once a repo has migrated, any edit to the frozen
`in-progress.md`. Canary `scripts/queue.test.sh` merges two queue-changing branches both ways. Readers:
`factory-detect.sh` (case 18), `check-plan-home.sh` and `panoply.sh apply` read the folder; `apply`
seeds `in-progress.d/README.md` only in a repo with no queue at all and never beside an existing table.
The kit's own queue is migrated (render is byte-identical to the old table). Rule text:
`documentation.md` ("Queue fragments"), `workflow.md`, `AGENTS.md`, `docs/agents/README.md`, the
roadmap and plan templates. Migrate an adopter in one PR: split each row into a fragment and the page
into the README, prove the render gives the same rows, replace the old file with the pointer.

Every CI job sets `timeout-minutes` (Dustin, 2026-11-18: "keep the code flowing"). A hung run fails at a limit near 2x the job's normal duration plus margin (Dustin, 2026-11-18: "Never wait; hang at 2x (Recommended)"; a 5-10 minute floor for jobs that take under a minute) instead of waiting out GitHub's 6 h default. The kit's own `verify.yml` sets 10/5/10. `scripts/templates/ci-verify.yml` starts adopters at 30/5/10, with a note to set 2x their own median plus margin. This pairs with the rule line "a hung main run is cancelled and rerun" in `git-workflow.md`, which now says 2x as well.

FIX — the feature-completeness gate, ported from dev-kit (2026-11-18). `scripts/check-feature-completeness.sh`
and its canary now ship in the kit. `User-facing: no - <reason>` takes any reason of 3+ characters that starts
and ends with a letter or digit, after `-`, `:`, `–` or `—`; it used to refuse "a read API" (the reason had to
open with three letters), and its bracketed dashes failed in a C locale. A bare or 1-char reason prints
`failing line: <the line>` and asks only for the reason instead of listing all five fields as MISSING. The
rule module stays in dev-kit (`.agents/rules/feature-completeness.md`); repos opt in through
`.github/gates.json` `feature_completeness`. Canary cases 4b-4g; kit CI runs it as a self-test.

Rule module `progress-board.md`, ported from dev-kit (Dustin, 2026-11-13): every repo has one live
progress board filled by one engine from the docs spine, and (new, item 6, ratified by Dustin as
written on 2026-11-13) every queue or roadmap row links its Plane work item, Figma frame and Miro board
from its Plan cell, a PR body from one `Links:` line, never guessed from other text. Panoply does not
carry `scripts/check-progress-board.sh` yet; item 1's CI gate binds where dev-kit's gate is installed.

Worklog fragments (Dustin, 2026-11-12). One shared worklog file made every merge to the default
branch conflict every other open PR, and each fix cost a CI run. A repo now records each change as one
NEW file, `docs/agents/worklog.d/<YYYY-MM-DD>-<slug>.md`. `scripts/check-docs.sh` passes a code change
that ADDS a file there (editing or deleting one, a dotfile or a `README.md` does not count), keeps
`DOCS_WORKLOG` and adds `DOCS_WORKLOG_DIR`; a repo is migrated when the dir exists, after which the old
`worklog.md` is frozen history and no longer satisfies the gate. Unmigrated repos keep the legacy
`CHANGELOG.md` / `HISTORY.md` / `worklog.md` target unchanged. Rule text (`documentation.md`,
`git-workflow.md`, `workflow.md`), `AGENTS.md`, `docs/agents/README.md`, the plan template's "On ship"
step, the CI and pre-commit templates and the adapt/audit commands all say the same. Canary cases 9-16.
Panoply keeps this `CHANGELOG.md` as its own running log. Migrate an adopter by creating `worklog.d/`
with a first fragment and adding a header line to `worklog.md` pointing at it.

The docs landing gate judges the whole PR (Dustin, 2026-11-11). `scripts/check-docs.sh --since <base>`
checks the combined change from the base to HEAD once, so the worklog line may sit in any commit of
the PR; PRs are squash-merged, so the PR is what lands. Before, every non-merge commit in the range
needed its own line, and a follow-up commit failed a PR that already carried one. The staged
(pre-commit) check is unchanged. Rule wording in `git-workflow.md`, `documentation.md` and
`AGENTS.md` says the same. Canary cases 6-8. Ported from dev-kit.

FIX — the Milestone evidence gate accepts any valid reference (Dustin, 2026-11-11). A ticked
milestone passes when any backticked path on the line exists or any `PR #n` on it resolves, which is
what the gate's own comment always said. It used to read only the last backticked text on the line
and ignore a PR reference whenever backticked text was present, so a line naming a real path and
then a label in backticks was refused; in dev-kit that caused five red runs in two days. A line
where nothing resolves is still refused, and the refusal now gives `plan:line`, every reference
that failed and the edit that fixes it. Canary cases 15-17. Ported from dev-kit.

Rule module `small-slices.md`: ship the smallest piece someone can try, a plan is a queue of slices,
build only what the slice needs, a PR past about 300 lines or 10 files splits or says why, and a brief
names one slice. It is the doctrine behind `scripts/check-pr-size.sh`, whose warning now points at it.
Ported from dev-kit with the 10 Ton wording removed.

PR size check, warn-only. `scripts/check-pr-size.sh` counts changed lines and files against the PR
base (defaults 300 / 10; docs, `*.md`, generated mirrors and lock files excluded; `SIZE_MAX_LINES`,
`SIZE_MAX_FILES`, `SIZE_EXCLUDE` tune it) and, past either limit, prints a CI warning and labels the
PR `big`. It never fails the build. Ported from dev-kit (#55) with stack-specific excludes dropped
and one fix: the exclude globs were expanded against the working tree, so a nested doc such as
`docs/area/x.md` was counted. Canary `check-pr-size.test.sh`, 8 cases, wired into self-tests. The adopter CI template carries
the same job, so `panoply.sh apply` installs both scripts.

FIX — the expert-review canary graded its cases against CI's own PR. Since the gate reads labels from
`$GITHUB_EVENT_PATH`, the canary run inside CI inherited the real PR's event file, and on a PR
labelled `trivial` every case skipped: 6 of 14 failed (dev-kit#56). The canary now unsets the
event file, PR number and base ref; each case sets its own.

FIX — two gates read the wrong thing in CI. `check-milestone-evidence.sh` dropped one-line hunks:
git writes them as `@@ -5 +5 @@` with no count, the line regex required one, and a change made
only of one-line edits (ticking a milestone, say) fell back to grading the whole plan, failing on
older milestones it never touched. `check-expert-review.sh` never saw the trivial escape in CI: no
workflow set `GITHUB_PR_NUMBER`, and CI checks out GitHub's test merge commit, whose subject never
starts with `trivial:`. It now reads the PR's labels from `$GITHUB_EVENT_PATH` (no token needed)
and the prefix from the merge commit's second parent, the PR's head. New canary cases fail against
the old scripts. Found building dev-kit's plugin-gaps plan.

FIX — the doc-map canary graded a hand-written `CLAUDE.md` as if it were a generated mirror. With
the mirror allow-list a repo can switch the `claude` mirror off and keep a one-line `CLAUDE.md` that
imports `AGENTS.md`; the canary then failed twice ("does not describe itself as an index", "every
rule module is named in the mirror index (got [0])"). It now grades a file only when it carries the
GENERATED marker. Found applying the allow-list to dev-kit.

Mirror allow-list. `sync-agents.sh` wrote every tool-native mirror in every repo: six single-file
copies of the index and two sets of per-rule `.mdc` files, whether or not anyone there used the
tool. A repo that commits its mirrors paid for that on every rule edit (one edit, 14 regenerated
files in dev-kit), and could not drop them without forking a kit script. `.agents/mirrors` now
lists the mirrors a repo wants (`claude copilot gemini conventions cline windsurf cursor
agents-mdc`, one per line). No file means every mirror, so adopted repos see no change. An empty
file or `none` leaves only the `AGENTS.md` index block. A switched-off mirror that this script
generated is removed on write and fails `--check` while it is still on disk; a file without the
GENERATED marker is hand-written and is never touched. Canary: `scripts/sync-agents.test.sh`, in
the self-tests job and installed by `panoply.sh apply` beside the script.

Continuous flow in `git-workflow.md`. A night with a dozen parallel sessions froze a repo: six
stacked PRs behind one conflict, merges waiting on a human, nothing enforcing the existing rules.
"One open PR per repo" is replaced by any number of open PRs, all based on the default branch,
none stacked (the stacking exception is gone). Green PRs merge through one mechanism, a merge
queue or, where the plan has none (GitHub Free private repos), a merge-train bot. A required `flow`
check fails a PR whose base is not the default branch, that is over 25 commits behind, or that
conflicts. Agent hooks refuse pushes to the default branch, stacked `gh pr create` and ending a
session with unpushed work; a breach scan reports what slipped through.

MIT LICENSE — the kit now carries an explicit license. It is a drop-in artifact people copy into
their own projects, and "no license" means nobody may legally reuse it, which defeats the purpose.
Adds `LICENSE` (MIT, 2026 the owner).

De-identified the publishing script. `scripts/init-template-repo.sh` hard-coded a personal work
personal work address as the commit identity it bakes into a new repo. It now reads the
operator's own `git config user.email`, overridable with `$AUTHOR_EMAIL` — the script's job is to
set up *someone's* template repo, not to stamp one person's employer address into it.

FIX — the kit's own two false statements about the context-file cap.

`doc-map.sh` and `sync-agents.sh` both presented 20,000 as a flat ceiling and described
truncation as SILENT. Both are wrong. Verified in Hermes source (`agent/prompt_builder.py`):
the cap is `max(20_000, context_window * 4 * 0.06)` — so 20,000 is the FLOOR an 8K window
hits (a 128K session caps at 30,720; a 200K one at 48,000) — and truncation is REPORTED,
with the dropped span named and a `read_file` pointer to the full text. An adopter sized a
32KB AGENTS.md to defend against the wrong number because the kit called a floor a wall.

Versions the **kit itself**, not any project it is applied to. When you edit a rule, command, agent,
or setting in this template, add a line here and tag a release (`vMAJOR.MINOR.PATCH`). This is the
human-readable "what governance changed between kit-versions" surface: read it before pulling a newer
kit into an already-adapted repo, so a rule change is reviewed rather than silently overwritten.

Semver, applied to governance:
- **MAJOR** — a rule reverses or a required placeholder/command changes shape (adapted repos need attention).
- **MINOR** — a new rule, command, agent, or module added (additive; safe to adopt).
- **PATCH** — wording, typo, or clarification with no behavioral change.

## [Unreleased]

- DOCS — **the queue tells the truth again.** Seven initiatives whose pull requests had already merged
  were still sitting in `in-progress.md` claiming an open branch, so the spine read as though nine
  features were in flight when one actually was. Each is folded into `governance/completed/` with its
  status and next step rewritten, `completed-features.md` gains an entry per feature, `roadmap.md`
  carries them under **Shipped** with their merge dates, and the only live row is the Algorithm's
  M4/M5. Ticked where the work is verifiably on `main`; left unticked, with the reason written down,
  where a classifier cannot tell the plan's subject from the claim it refuses (the launch gate's own
  milestones) or where the artifact lives outside this repo (the Hermes plugin). `scripts/panoply.sh`'s
  pointer to the self-update plan follows the folder, and `completed-features.md` retires its own
  example entry, which its footer says to delete once a real feature ships.

- FEAT — **claims are evidence, and comments are not decoration: the two gaps worth taking from the
  public `anti-slop` rulebook.** MINOR — a new rule module and a new gate; no rule reverses and no
  required placeholder changes shape, so an already-adapted repo pulls this one without rewriting
  anything it has already written. Read in full and compared module by module, the upstream project
  (MIT, 38 prose rules across five skills) overlaps this kit almost everywhere: the accessibility floor
  and the loading/empty/error trio already live in `frontend.md`, the visual axes in `design-system.md`,
  the no-fabrication prohibition in `spec.md` and `wireframe-first.md`, and its own premise — a filter,
  not a style guide — is what the design-system module already says. It also ships **no mechanical
  gate**, which is the whole reason only one of the two gaps below could be gated.
  `.agents/rules/claims.md` (new) forbids any claim a reader sees that is not real and traceable:
  invented statistics and metrics, fake terminal or dashboard decoration, fabricated testimonials and
  logo walls, unverifiable security or compliance claims, pricing that has drifted from behaviour, and
  sample data presented as production. It states its own honest limit in the module — **no script can
  tell a real number from a plausible invented one without already knowing the truth** — so the claims
  half is doctrine plus the review question ("says who?"), not a gate that would pass while the claim
  went unexamined. Adopter impact: nothing to change; the module is pruned like any other if a project
  ships no user-visible text.

- FEAT — **the comment half is gated, and only over the lines a change adds.** `scripts/check-comments.sh`
  (new), with a mutation-tested canary at `scripts/check-comments.test.sh` (34 assertions), refuses a
  change that adds a decorative banner, an emoji marker, a workflow-narration comment, an end marker, or
  an empty label — naming the file, the line, and the shape, with `COMMENTS_OFF=1` as the declared
  escape hatch. It grades only the lines this change adds, and that is the design, measured before it
  was chosen: this repo's own tree carries **177 pre-existing banner comments** (found with the gate's
  `--tree` audit mode), so a tree-wide gate would have been red on the pull request that introduced it
  and on every pull request after. Documentation files are never scanned, and the gate excludes its own
  sources by path, so a rule module or a changelog quoting `// ===== Auth =====` is read as discussing
  the convention rather than using it. It exits 2 rather than reporting a pass when its diff base does
  not resolve or `--since` arrives empty, it prints how many comment lines it inspected and says
  distinctly when it inspected none, it never mutates the tree it judges, and an all-caps label is a
  note that cannot fail the build because TODO/FIXME and acronyms share its shape. Its stated limits:
  it cannot judge whether a comment is worth keeping (a restating comment passes it), and it does not
  read a trailing `#` or `--` comment. Adopter impact: the gate runs on pull requests over the lines a
  change adds; set `COMMENTS_OFF=1` deliberately while a pre-existing backlog is folded in.

- FEAT — **the comment gate is wired where it can actually block.** One step in this repo's
  `.github/workflows/verify.yml` and the same step in the shipped `scripts/templates/ci-verify.yml`, both
  scoped to pull requests and using the PR base SHA, plus the canary in both self-tests jobs. The gate's
  own pull request is therefore the first thing it grades, and a gate that silently stopped detecting
  would be caught by CI rather than by an adopter.

- FEAT — **the ship phase is gated: a launch record, or the ship claim is refused.** Phase 6's gate
  cell in `factory-phases.tsv` was `-` — a stated gap the kit calls "not a licence" — and the same was
  true of `Verify`. Nothing stood between "verify passed" and "in production": a plan could tick its
  ship milestone and every gate stayed green. `scripts/check-launch.sh` (new, with a mutation-tested
  canary) closes it: a change that marks a **ship** milestone complete must record, in the feature
  folder, that the thing was launched **and** a rollback line — a sibling `launch.md`, or a `## Launch`
  section in the plan. It is presence-only and change-scoped, it never guesses the deploy mechanism
  (Vercel / docker-compose / a bare box — a stack-agnostic kit cannot know), and a record that names
  only the launch or only the rollback is refused. `factory-phases.tsv` now names
  `scripts/check-launch.sh` for phase 6, and `factory-phases.md` says which phases remain ungated
  (4 and 5) instead of lumping all three together. `LAUNCH_OFF=1` is the deliberate-exception hatch.
- FIX — **the kit's own CI template shipped a secret scan it had COMMENTED OUT.** `ci-verify.yml`
  (and this repo's `.github/workflows/verify.yml`) listed a `# - name: Secret scan` step that was
  disabled — a stated capability the artifact did not provide, the exact "guarantee the code does not
  give" defect class the kit exists to remove. Both are now **ON**, as a pinned, checksum-verified
  **binary** rather than `gitleaks/gitleaks-action`: the action refuses organization repos on a free
  plan ("License key is required"), so it fails on the very repos the template targets. The step
  downloads `gitleaks_8.28.0_linux_x64.tar.gz`, checks it against the vendor-published SHA-256
  (`a65b5253…a840eb`, verified against the release's own `checksums.txt`) before running it, and scans
  only `base..HEAD`. Unlike an SCA tool it needs no stack and no lockfile — it scans a diff — so it is
  the one supply-chain-adjacent gate that is genuinely stack-agnostic. Proven: a planted token makes
  it exit 1, a clean commit exits 0.
- FIX — **the doctor silently skipped inside a git WORKTREE.** `panoply.sh check` guarded itself with
  `[ ! -d .git ]`, but a linked worktree (and a submodule) has `.git` as a **file** — a gitdir pointer —
  not a directory. So inside every worktree the doctor printed `not a git working tree (nothing to
  check)` and **exited 0**: the check did not run, and the exit code said everything was fine. That is
  the exact false green this kit exists to remove, in exactly the environment parallel agent work uses
  (the adopters create one worktree per task). It now asks git — `git rev-parse --is-inside-work-tree` —
  instead of stat-ing `.git`. `PANOPLY.TEST` gains an adversarial case that builds a real worktree and
  asserts the doctor does NOT skip; mutation-tested, it goes red against the old guard.
- FIX — **restore the PR-context guard on the gate steps.** `Spec coverage` and `Wireframe` in
  `.github/workflows/verify.yml` (and `Spec`, `Spec coverage`, `Wireframe`, `Agent readiness` in
  `scripts/templates/ci-verify.yml`) ran without `if: github.event_name == 'pull_request'`. Every one
  consumes `${{ github.event.pull_request.base.sha }}` as `--since`, which is empty on a `push`, and
  every gate refuses an empty base SHA by design — so each push to `main` went red in `Spec coverage`
  with `refusing --since with an empty base SHA`. The guard was lost when PR #41 inserted the Wireframe
  step between the `Spec coverage` step's `run:` and its `if:` line, re-binding the `if:` to the new
  step. Both files are now guarded, and the adopter template no longer ships the same defect.
- FIX — **the stale self-description AGENTS.md carried about its own mirrors.** The preamble still said
  the tool-native mirrors were "self-contained" by way of `sync-agents.sh` inlining every rule body, and
  the rules section repeated it verbatim ("ARE self-contained — `sync-agents.sh` still inlines the
  complete bodies"). Both were false since the mirror-index change: single-file mirrors carry the index,
  only per-rule `.mdc` files carry full bodies. `AGENTS.md` now states the real, format-dependent split
  itself and points at `sync-agents.sh`, the one place that decides a file's format. **17937 → 18151
  chars** — the fix grew the file and still clears the 20,000-char loader cap by ~1.8KB, so `--check`
  stays green.
- FIX — **a truncation budget, and an accurate statement of what each mirror is.** `doc-map.sh --check`
  now refuses when `AGENTS.md` reaches the ~20,000-char cap its own loader truncates at — a truncated
  read is silently wrong, and it had only ~2.5KB of headroom. A truncated file is worse than a large
  one: the reader gets a prefix and no error. The mirror notice was also corrected to state the real,
  deliberate split rather than implying one rule: **single-file mirrors carry the index** (they are
  read whole by tools that can open a named path), while **per-rule modules carry each rule's full body**
  (so a tool that loads one file, or cannot follow a path, still gets complete text for the rules that
  apply to it). Rule bodies remain canonical under `.agents/rules/*.md` — one home, no drifting copy.


- FEATURE — **`doc-map.sh` + context-budget canary.** `sh scripts/doc-map.sh` indexes every document
  in the repo — declared purpose, size, freshness — so an agent reads ~2k tokens of index instead of
  grepping and opening files blind. `--json`, `--dir`, `--check`, `DOC_MAP_OFF`; no dependencies.
- FIX — **the generated mirrors were inlined corpora, and are now indexes.** `CLAUDE.md`,
  `CONVENTIONS.md`, `GEMINI.md`, `.clinerules/`, `.github/copilot-instructions.md` and the Windsurf
  mirror each carried all ~184KB of rule bodies (~47,000 tokens read at session start) while claiming
  to be self-contained — they were **silently truncated** by harnesses that cap the file, so they
  neither fit nor were complete. `AGENTS.md` had already been converted to an index for exactly this
  reason; the mirrors had been left behind. **47,187 → 1,769 tokens each (27x).**
- FIX — **conditional rules no longer force-load.** Every Cursor `.mdc` was `alwaysApply: true`, so a
  session loaded the whole ~189KB corpus regardless of the task. A module now carries the activation
  condition from its own `Applies when:` line; 8 of 20 are always-on, 12 load only when the work
  matches. **~47,000 → ~20,592 tokens forced at session start.**
- FIX — **`doc-map.sh`'s own flag parser only read `$1`**, so `--dir X --check` silently ignored
  `--check` and printed a table — a run that looked like it validated a subtree and had not. Flags are
  parsed in a loop now, and the canary covers the multi-flag form.
- FIX — **the doc classifier matched relative paths only**, so `--dir /abs/path --check` classified
  every file as an ordinary doc and **passed a repo whose rules were unindexable**. Same failure class
  as a check that runs somewhere other than where it believes it is.


- PATCH — **three verified SME findings fixed**: (1) the adoption runbook said the kit repo was
  *public* and told you to use `npx degit` — it is **private**, so that 401s at the first step of every
  adoption; the path is now an authenticated clone with an explicit "verify the clone succeeded" step.
  (2) `factory-phases.tsv` claimed "the detector never hard-codes the sequence" while the detector
  hard-codes it in **10** places — the header now states exactly what is data (ids, names, artifacts,
  gates) and what is code (the decision rule), because a stated guarantee the code does not provide is
  the defect class this kit exists to refuse. (3) `stat -c` is GNU-only, so the newest-by-mtime fallback
  silently ranked nothing on BSD/macOS while looking like it had compared — now dialect-tolerant.


- PATCH — **fix two gates that ignored a markdown-wrapped `n/a`**: `check-wireframe.sh` and
  `factory-detect.sh` matched the wireframe opt-out only when whitespace followed the colon, but a real
  spec line reads `- **Wireframe:** \`n/a — reason\``. The opt-out silently did not match and the keyword
  fallback then read the *reason text* ("no user-facing surface") as evidence the spec WAS user-facing —
  both halves of the rule failing the same way. The pattern is now decoration-tolerant
  (`[^[:alnum:]]*n/a`), with a regression canary. Found by running the gates on their own spec, which is
  how the M6 end-to-end proof was designed to find exactly this class of defect.
- MINOR — **the factory's own build replayed through its own phases (M6)**: the archived harness's
  capability accounting from the real 183-file tree (no unaccounted row), all 6 ADRs copied as history,
  the four non-duplicate skills landed, and two more detector defects found by the replay — `completed/`
  leaking into the feature list, and the queue consulted before the branch. Escape hatch unchanged.


- MINOR — **plan→code reconciliation (M5)**: `scripts/check-milestone-evidence.sh` + 11 canaries, wired
  into CI and the adopter template. A completed milestone (`- [x]`) must name resolvable evidence — a
  backticked path that exists, or a `PR #NN` that resolves — closing the second seam the audit named
  (M1 closed spec→plan). Grades **only the milestone lines the change wrote**, so touching an older plan
  is not blocked by debt that predates the rule. It cannot tell whether the claim is true, only that
  evidence was offered and resolves. Escape hatch `MILESTONE_OFF=1`.


- MINOR — **the wireframe gate (M4)**: `scripts/check-wireframe.sh` + 12 canaries, wired into CI and the
  adopter template. Presence only — a user-facing change must have `wireframe/index.html` and
  `interviews.md`, or a reasoned `n/a`. It cannot judge whether the screen is good, which stays a review
  question. A bare `n/a` is refused (the reason distinguishes a deliberate opt-out from an accidental
  skip), and the spec's own reasoned `n/a` wins over keyword vocabulary, so "internal CLI, no screen" is
  not read as requiring one. Proven on real artifacts: the actual factory spec is refused without its
  wireframe and passes with the real pair. Escape hatch `WIREFRAME_OFF=1`.

- MINOR — **the wireframe rung (M3)**: `.agents/rules/wireframe-first.md` (the fixed sequence, the
  path contract, the one-sentence skip test, and the interview protocol with the mandatory refuter and
  the "changed what" column), plus `wireframe/index.html` and `interviews.md` templates. Proven with a
  real wireframe and a real interview against the factory's own US-1 — 4 design changes and 3 recorded
  non-changes. Figma was tested and removed on evidence: its REST API cannot author a design, so an
  agent could not produce the artifact. Also: the detector's O6 metasyntax rule and BACKFILL flag, and
  `check-rule-fork.sh` separating "drift found" from "could not audit".

- MINOR — **the factory phase model and detector (M2)**: `scripts/factory-phases.tsv` (the seven phases
  as data) + `scripts/factory-detect.sh` (the 12 observations and a fixed precedence rule, reporting the
  phase, the evidence, and the next step) + `.agents/rules/factory-phases.md`. Detection only — acting on
  a phase is a later milestone, so a wrong answer cannot silently drive the wrong work. 16 canaries, 4
  mutation-tested. Escape hatch `FACTORY_PHASE_OFF=1`. Cannot see: whether an artifact is any good, or
  the difference between "milestones ticked" and "actually shipped".

- DOCS — plan doc for the coverage rivet (`docs/agents/governance/spec-plan-coverage/`), with the review
  checklist the expert-review gate requires of a structural change.

- FIX — a CI step cannot carry two `run:` keys. Inserting the coverage canary inline after a `run:` line
  with no trailing newline produced a duplicate key; GitHub rejected the whole workflow and reported a
  failure with ZERO jobs in 0s (invalid YAML, not a failing test). Same defect was in the adopter
  template. Guard: validate a workflow parses before pushing — zero jobs means the file, not the code.

- MINOR — **the spec→plan coverage rivet** (`scripts/check-coverage.sh` + `scripts/check-coverage.test.sh`,
  11 canaries). The spec rung and the plan rung were each sound and each blind to the other: nothing
  verified that a plan covers what its spec requires, so a plan could look thorough and omit a third of
  the requirements with every gate green. The gate enforces BOTH directions — a requirement claimed by no
  milestone fails, and a plan citing a requirement the spec never declared fails — which is what makes
  the pair agree rather than merely look complete. Wire into CI beside the spec gate; plan doc gains the
  `## Spec coverage` table (template + `.agents/rules/spec.md` doctrine). Escape hatch `COVERAGE_OFF=1`.
  Cannot see: whether a cited milestone genuinely delivers the requirement — that stays a review question.

- MINOR — **the software factory: spec + plan for consolidating panoply and the archived harness into
  one phase-aware factory, with wireframe-first design.** Written under the method it describes (expert
  debate -> persona interviews -> wireframe -> plan), per the owner's instruction to build it with the
  methodology being built. Adds the two rungs the process never had: requirement-level spec->plan
  coverage (the seam a planning audit proved is missing and evidenced with real drift in this repo),
  and a wireframe rung with simulated interviews that run BEFORE backend work. Design decisions from
  three practitioner debates are carried into the requirements rather than smoothed away, including
  the architect's position that the phase model stays data+doctrine and no Node runtime enters the
  zero-dependency shell kit. Plan: `docs/agents/governance/software-factory/{spec,plan}.md`, M1-M6.

- PATCH — the kit's own `panoply.test.sh` no longer builds its "old doctor" fixture out of
  `origin/main`. Main now carries `_PANOPLY_GENERATION`, so a fixture sourced from it stopped being an
  old copy the moment #35 merged — the case passed on its branch and went red on main. A fixture built
  from a moving ref tests the ref, not the behaviour; it now strips the marker from the current doctor,
  which is state-independent. Found by running the suite on merged main, not by CI.

- PATCH — the `n/a — no user-facing surface` form is stated to cover internal tooling, CI, a script or
  documentation, not only a library. Found when the new interview check (correctly) refused the kit's
  own `kit-self-update` spec: the rule said what the `n/a` form accepts but did not say that a
  maintainer-only change qualifies, so the escape read as library-specific.

- PATCH — **the doctrine told agents five agent-readiness checks the gate does not run, and never
  mentioned a required gate that does.** Same defect class as the expert-review lie (#31), swept
  across all eight gates. `agent-readiness.md` claimed the gate runs a "smoke test with only
  `LLM_BASE_URL`/`LLM_API_KEY`/`LLM_MODEL` set" (there is no smoke test; the gate never runs the app),
  that MCP schemas are generated "**and in sync with the API schemas**" (only generation is checked),
  and that "no vendor LLM endpoint **or model identifier**" is hardcoded (the pattern matches
  endpoints/SDK imports only — a hardcoded `gpt-4o` passes; reproduced). The same module never named
  two checks the gate DOES run (non-human scoped principal, `--since` surface drift) nor its
  `AGENT_READINESS_ENFORCE=warn` opt-in. `workflow.md` said `check-plan-home.sh` "enforces this" where
  the gate checks plan-file *location*, not "a plan is a roadmap row"; `documentation.md` framed the
  same-change contract as "never a tool-only permission gate" while `check-docs.sh` does enforce its
  worklog core; `git-workflow.md` said `check-docs.sh --since` "walks every commit" (it skips merges)
  and never told agents `check-conflict-markers.sh` exists — a required per-PR gate with a
  `CONFLICTS_OFF=1` hatch named nowhere they read. `spec.md` gained the gate's wiring exemption and the
  `docs/PLAN.md`-has-no-spec-home limit; `algorithm.md` gained the real structural predicate, its
  overrides and its exit-2 ref guard; `documentation.md` gained `DOCS_OFF`/`DOCS_EXEMPT` and the
  rule-fork audit it never mentioned. Every claim was checked against the script and behavioural
  reproductions; the full 30-row table is `AUDIT-promises.md`. Two behavioural defects are REPORTED,
  not fixed (owner's call): `check-docs.sh`'s ref guard exits 1 where the other four gates exit 2, and
  the conflict gate's `--since` path list can silently narrow. **No gate behaviour changed.**
- PATCH — the interview check is scoped to specs THIS CHANGE touched. Found by simulation: requiring
  the section of every spec in the tree failed a change over a pre-existing spec it had nothing to do
  with — including the kit's own governance specs, which are about the kit rather than a product with
  users. Same change-scoping rule the expert-review gate needed.

- MINOR — **planning now interviews four user personas (simulated) before any UI/UX or functional
  decision, and `check-spec.sh` enforces the section exists.** The spec names the project's OWN user
  personas — domain roles (a producer, a gaffer, an edit assistant, a post supervisor), never software
  roles — and planning simulates an interview with four of them, recording what each surfaced and
  **which screen, flow, field or rule it changed**: the interviews are the input to design, not a
  write-up after it. The artefact states plainly they are SIMULATED role-plays and is never written as
  a real quote from a real person; a genuinely-interviewed real user supersedes the simulation and is
  named. `docs/agents/_templates/spec.md` carries the section and a four-row table; `.agents/rules/spec.md`
  (item 7 + the pass) makes it binding; `scripts/check-spec.sh` refuses a spec that omits it, loosely
  matching the heading (either word order) and accepting the explicit `n/a — no user-facing surface`
  form for a repo with no UI. Escape hatch `SPEC_INTERVIEWS_OFF=1`. The canary grew 16 → **21** checks,
  including the adversarial case and three mutations (detection disabled, heading widened, off-switch
  dead) proven to go red.

- MAJOR — **the plan never brought in the industry the software is FOR, and 13 persona files were
  invoked by nothing.** Two connected defects, one change. (1) The spec rung asked for software-role
  input only; the spec template now carries a **`## Domain & outside experts`** section naming the
  industry/domain (`{{DOMAIN}}`) and recording each consulted outside practitioner's role and what they
  said (`<expert role>` / `<what they said>`) — placeholders only, never a fabricated quote — and
  `.agents/rules/spec.md` (item 6 + the pass + honest limits) and `workflow.md` (Planning Workflow)
  make it binding. (2) `.agents/personas/` held 12 personas + a README; **no gate, command, or rule
  invoked any of them**, and `.agents/rules/workflow.md`'s "four default personas" (Security,
  Performance, Maintainability, UX) mapped to zero files. **10 were deleted**, each mapped to the rule
  module that already does its job (`ui-designer` restated `design-system.md` almost section for
  section; `security-engineer`/`code-reviewer` → the Expert Review dimensions; `backend-architect`/
  `database-optimizer`/`frontend-developer`/`software-architect` → their rule modules; `cto-review` →
  `quality-bar.md`); **2 were kept and wired into planning** — `ux-designer` and `ux-researcher` are
  now the spec-time consultations the `## Domain & outside experts` section names, so UI/UX is a
  *planning* input, not a post-plan review. `workflow.md` now says plainly that its list is four review
  *dimensions*, not personas. Adapted repos: the persona deletions and the plan/spec template changes
  need attention; wire the domain section into your spec authoring. **No new gate** — whether a named
  expert is real is unjudgeable by a section-presence check, which would pass on a fabricated expert
  and block no real mistake (the honest residue is stated in `spec.md`, not automated). Persona count
  12 → 2, a counted number.
- PATCH — **the new canary and simulator carried two shellcheck findings the CI ShellCheck flags and
  the dev box's older one does not.** `scripts/panoply.test.sh` captured output with an `A && B || C`
  chain (SC2015) and `scripts/simulate-adopters.sh` used a useless `cat` in a pipe (SC2002); both are
  info/advisory locally but fail the `Lint (shellcheck)` step on CI. Replaced the capture with an
  explicit redirect and dropped the `cat`. No behaviour change.

- MINOR — **an adopted repo can now pull kit fixes deliberately, and a stale copy of the kit can no
  longer report a clean bill of health.** The kit is adopted by ~11 repos that each keep their OWN copy
  of `scripts/panoply.sh`, `sync-agents.sh` and the rule modules, and nothing brought a fix forward.
  Four owner-verified consequences, each now fixed and canary-proven: (1) **a false green** — an old
  adopter's own doctor reported `OK — kit v1.4.0 applied and current` (exit 0) on a repo the current
  doctor calls `HALF-APPLIED` (exit 11); measured on a copy of a pilot repo, own-doctor 0 vs
  current-doctor 11. The doctor now embeds a GENERATION marker (`_PANOPLY_GENERATION`) and reports a new
  state `SELF-STALE` (exit 15) with three tells — the running copy carries no marker, a reachable kit
  source disagrees, or the repo's own committed `scripts/panoply.sh` is an older generation — and never
  claims OK over an obsolete layout. A version-string comparison was rejected: between releases both
  copies report `unreleased`, so it detects nothing in the exact case the false green appears.
  (2) **a lying stamp** — `apply` on a drifted repo kept every local file, changed nothing, and still
  rewrote `kit_sha`, certifying code that was not installed; reproduced on a copy of a pilot repo.
  `apply` now prints a per-file disposition (`ADDED`/`KEPT`/`DRIFTED`/`FORCED`), sets a `_drifted` flag,
  stamps `<version>+drifted` instead of claiming current, and exits 12 — the stamp certifies the STATE,
  not the attempt. (3) **an unrecoverable destructive path** — `--force-scripts` overwrote a
  locally-edited script with no `.bak` (the kit's own source named a pilot repo's `check-docs.sh` work as
  what it would destroy); it now writes `scripts/<file>.panoply-bak` before overwriting and prints the
  path, collision-safe across repeated runs, and writes no backup for a file it did not overwrite.
  (4) **no update path** — new `migrate` subcommand translates an OLD-layout adopter (`docs/claude/` +
  `.claude/rules/`, 9 of 11 adopters) onto the current layout (`docs/agents/` + `.agents/rules/`),
  reporting the translation BEFORE performing it, copying the adopter's own adapted content forward,
  never deleting the old tree, and refreshing the doctor itself (with a backup). No auto-pull: doctrine
  is that a rule change is reviewed, not silently overwritten. Canary 18 → 36 checks; each new
  behaviour mutation-tested (neutering self-stale detection turns 4 red; removing the drift stamp guard
  1 red; removing the drift exit 1 red; removing the backup 1 red; removing the migrate translation
  report 1 red). Simulated against three throwaway adopter repos (old-layout, current-with-local-edits,
  lying-stamp) — see `scripts/simulate-adopters.sh`.

- MINOR — **the expert-review gate was a file-presence check wearing a review gate's name.** Its two
  required checks were TREE-GLOBAL: `find docs/agents -name plan.md` matched a plan for ANY feature,
  and `grep -rlE '^[[:space:]]*- \[[ xX]\]' docs/agents` matched any checklist line anywhere. Once a
  repo held one finished plan, both were satisfied for every later PR, so a 200-line structural change
  with no plan and no review passed — the gate could not distinguish "this PR was reviewed" from "this
  repo has ever contained a plan". Review evidence must now be a plan doc the change itself ADDED or
  MODIFIED (`git diff --name-only <base>...HEAD`, the same scaffold `check-spec.sh` /
  `check-algorithm.sh` use), and the checklist must live in that touched file. The canary gains the
  adversarial case (plan for feature A in the tree, large feature-B change with no plan → REFUSED) plus
  its positive control, and both halves of the old rule were mutation-tested: reverting either one
  turns the canary red (4 checks and 1 check respectively). Also replaced `git show --stat | tail -1`
  (a TOTAL row in some git versions, a filename in others) with a summed `git diff --numstat`.
- PATCH — **`workflow.md` promised four expert-review checks the gate does not run.** The rule module
  (one of the three that may never be deleted) claimed `check-expert-review.sh` verified a
  `checklist.md` with ≥1 *unchecked* item, a new `adr.md` section since the base branch, and
  unconditional ≥2-persona sign-off. The gate had deliberately dropped the unchecked-item rule (it
  blocked a repo that had *finished* its work — the definition of done — until someone added a fake
  open task), has no ADR logic at all, and checks sign-off only behind the opt-in
  `EXPERT_REVIEW_REQUIRE_SIGNOFFS=1`. The doctrine now states the gate's real contract — review
  evidence that EXISTS for this change, a plan doc and a checklist item (checked or unchecked), with
  sign-off as a review obligation unless a repo opts in — and says plainly what it does not check. A
  doubled phrase in `AGENTS.md` ("the architecture-boundary check in the architecture-boundary check
  fails the build") is fixed. Untruths in an always-on rule module teach every agent to trust a
  control that is not there; that is the doc-bug class this fixes. No scripts changed.

- MINOR — **`apply` installed 3 fewer gates than the CI template invokes, so a freshly-adopted repo's
  first PR died.** The install list was a hand-kept literal; `check-spec.sh`, `check-expert-review.sh`
  and `check-agent-readiness.sh` were missing from it while `scripts/templates/ci-verify.yml` ran all
  three, so `apply` deterministically produced the kit's own exit-11 half-applied state (reproduced:
  adoption into a throwaway repo → 10 files, no `check-spec.sh`). The list is now DERIVED from the
  template's own `run:` lines plus each script's canary, so the applier and CI cannot drift apart again.
  Verified: 0 template dependencies missing after adoption, was 3.

- MINOR — **the rule-fork gate guarded 4 of 9 always-applicable modules, and reported a dropped module
  as soft.** `check-rule-fork.sh` covered only `workflow quality-bar git-workflow documentation`, so a
  fork with `algorithm.md` and `spec.md` deleted returned rc=0 "no policy drift" — the exact failure its
  own header cites. Anchors now cover all nine always-applicable modules (13 anchors), and absence of an
  ALWAYS module is HARD drift while a conditional module (`database`, `frontend`, …) stays soft, since
  only the latter is a legitimate adaptation. Canary 18/18 and it now asserts anchor-list COVERAGE —
  mutation-testing found that reverting 13 anchors to 7 left the whole canary green.

- MINOR — **two canaries existed, passed, and ran in no CI.** `check-docs.test.sh` and
  `check-expert-review.test.sh` were wired nowhere, so the two widest-blast-radius gates (both blocking
  on every PR) were the two with no way to prove they still detect. Both are now steps in `verify.yml`
  and in the shipped template.

- PATCH — **`check-agent-readiness.sh` used the pre-fix ref guard.** Its `--since` validation was a bare
  `git rev-parse --verify` where the other four gates use `-q --verify` + exit 2; the same question must
  get the same answer in every gate or the divergence is the bug. Now matches the house pattern.

- MINOR — **a generated file can no longer reach main carrying an unresolved merge conflict.** `AGENTS.md`
  did exactly that: a hand-resolved conflict kept BOTH sides, so the file shipped a literal `<<<<<<< HEAD`
  and a doubled, empty `PANOPLY:RULES` block — and every gate passed, because `sync-agents.sh --check`
  validates only its own generated block and no other gate reads the bytes. An agent reading that file
  received two contradictory instruction sets with no signal anything was wrong. Adds
  `scripts/check-conflict-markers.sh`, CI-wired as a required per-PR step. The design is `a pilot repo`'s
  conflict sweep promoted out of its `check-docs.sh` into a gate of its own; a `git grep -nE` single pass
  measured 16 ms against 431 ms for a file-by-file loop (27x), and the pattern is a regex so the script
  cannot match itself. One upstream defect fixed: `git grep` exits 1 both for "no match" and for some
  failures, so a search that never ran read as clean — a fatal exit now refuses with exit 2. A lone
  `=======` line is reported but does NOT fail, since a Markdown heading underline is legal and an
  always-red gate is worse than none. Canary 15/15, and it pins the blind spot (case 6: `sync-agents
  --check` passes on the file this gate rejects) so the reason for the gate is re-argument-proof.

- MINOR — **policy drift between the kit's rules and a fork is now detected.** `.agents/rules/*.md` and a
  forked copy (the harness's `.claude/rules/*.md`) diverged silently: measured module-by-module, two
  shared rungs were simply missing from the fork — the Algorithm pass and the spec rung — while the other
  seven differences were legitimate adaptation (retargeted paths, filled placeholders). Adds
  `scripts/check-rule-fork.sh`, a read-only anchor-based detector that fails when a shared policy anchor is
  missing with no allowlist entry and exits 2 if its own anchor list rots, so it cannot become a silent
  no-op. A line-diff was rejected (it flags adaptive noise and would be always-red); generating one repo's
  rules from another's was rejected as coupling. Canary asserts both directions and exits 2 on anchor rot.

- PATCH — **two gates could not be escaped and one silently stopped guarding.** `check-expert-review.sh
  --since <unresolvable-ref>` failed OPEN: `git rev-list` errored, the loop body never ran, and the gate
  reported OK — deregistering itself in the exact checkout it exists to guard. It now refuses with exit 2,
  matching `check-spec.sh` / `check-algorithm.sh`. `check-docs.sh` and `check-expert-review.sh` had no
  escape hatch at all, contradicting the kit's own hatch doctrine, so adds `DOCS_OFF` and
  `EXPERT_REVIEW_OFF`. Also fixes a real hole found while testing: a docs-only change in a repo with no
  worklog target was refused, blocking a fresh repo's first markdown commit — the worklog is now resolved
  lazily and only matters when code actually changed. Both gates had NO test, which is how the fail-open
  survived; adds `check-docs.test.sh` (5 cases) and `check-expert-review.test.sh` (4 cases), each
  mutation-tested to prove it goes red.
- PATCH — **the kit's gate self-tests no longer run on every PR, and the plan-home gate finally has a
  canary.** Two findings from the adversarial audit. (a) `.github/workflows/verify.yml` and the shipped
  template ran the gate self-tests (`check-spec.test.sh`, `check-algorithm.test.sh`,
  `check-plan-home.test.sh`, `check-agent-readiness.test.sh`, `panoply.test.sh`) on EVERY pull request —
  4 of the 11 steps of the shipped template — re-proving the kit's own canaries on unrelated product PRs.
  A docs-only PR cannot tell anyone whether a gate still detects, so this was cost with no signal. The
  self-tests now live in a separate `self-tests` job gated on the kit's tooling changing
  (`scripts/**`, `.agents/rules/**`, `.github/workflows/**`) — detected in one step because GitHub has no
  native per-job "paths changed" condition — and always run on push to the default branch, so drift
  cannot hide behind the filter. The required `verify` job is unchanged for every PR. (b)
  `check-plan-home.sh` was CI-wired in the template with no canary of its own: the kit was trusting a gate
  nobody had seen fail. New `scripts/check-plan-home.test.sh` (13 checks) asserts both directions — a
  stray root `PLAN.md`, a root `*-plan.md`, and a flat `docs/agents/plan.md` are REFUSED; a plan in the
  doc spine (`docs/agents/<area>/<feature>/plan.md`) PASSES; the canonical `roadmap.md` is not a stray; a
  repo with no roadmap is refused; `PLAN_HOME_ALLOW` scopes one path; `PLAN_HOME_OFF=1` lifts it; and
  `--staged` refuses a newly staged stray but passes an edit to an already-tracked one. It is added to
  the scripts `panoply.sh apply` installs, so adopters get the canary their CI template now runs.
  Mutation-tested: neutering `is_plan_shaped` turns 7 checks red, making `is_allowed` block everything
  turns 3 red.
- PATCH — **`AGENTS.md` stops shipping a second copy of the ruleset.** `sync-agents.sh` inlined the
  full text of every `.agents/rules/*.md` module (~157KB) between the `PANOPLY:RULES` markers, so the
  rule corpus was shipped twice — once canonical under `.agents/rules/`, once re-rendered in
  `AGENTS.md` — and `AGENTS.md` grew to 170,809 bytes. Beyond contradicting the kit's own "one fact,
  one home" doctrine, the inlining did not achieve its stated goal for the tools it named: a runtime
  that loads `AGENTS.md` and truncates it (~20K chars here) silently drops the middle, so the tool got
  neither the whole ruleset nor a working pointer. `AGENTS.md` now carries a generated **index** — module
  → one-line description → path to read — between the markers (`AGENTS.md` is now 15,546 bytes, under
  the 20K cap, so nothing is truncated). The **tool-native mirrors are unchanged and stay
  self-contained**: `sync-agents.sh` still inlines the complete bodies into each `CLAUDE.md` /
  `GEMINI.md` / `.cursor/rules/*.mdc` / etc., so a single-file tool still gets the whole ruleset. The
  MIRROR block is unchanged and still verbatim in every mirror. The canonical text stays
  `.agents/rules/*.md`. `sync-agents.sh --check` is unchanged in shape (still CI-wired, still fails on a
  stale index block).
- MAJOR — **the kit had two queues for one fact; it now has one.** `.agents/rules/documentation.md`
  named `docs/agents/in-progress.d/` (one file per task) as the tactical queue and `in-progress.md`
  as its "generated view" — but the kit repo has no `in-progress.d/` at all, so the flagship repo did
  not use half the spine it mandates, and the rule told every agent to write a Next step into a
  fragment that does not exist here. `in-progress.md` is the queue: it is the file the onboarding
  contract in `AGENTS.md`, `docs/agents/README.md`, `scripts/panoply.sh`'s scaffold, the
  `panoply` skill, and `scripts/check-plan-home.sh`'s allowlist all reference, and the only one that
  can be dogfooded today. Every reference to the directory is removed from `documentation.md`,
  `workflow.md`, `AGENTS.md` (mirrors regenerated) and `docs/agents/README.md`. Archived completed
  plans and released changelog entries keep their historical wording — an archive records what
  shipped, so it is not rewritten.

- PATCH — **the spec gate no longer demands a spec for wiring.** `CODE_RE` matched any `.yml`, so
  `.github/workflows/*.yml` — a CI workflow, a pre-commit hook, a tool config — counted as structural.
  Adding a gate step would have demanded a spec *for the wiring that runs gates*, which is the same
  ceremony the rule's scope test forbids, and it mis-classified the kit's own adoption of the gate.
  New `CONFIG_RE` exempts `.github/**`, `.agents/**`, `.pre-commit` and tool configs before the suffix
  rule is consulted. Canary cases 13 + 14 prove both directions: a workflow edit passes, and a `src/`
  change is still refused, so the exemption cannot quietly swallow real code.

- PATCH — **the kit repo now dogfoods the spec gate, and CI proves it detects.** PR #21 wired
  `check-spec.sh` into the shipped CI *template* but never into this repo's own `.github/workflows/verify.yml`,
  so the rung shipped unexercised: no runner had ever invoked it. Adds the `Spec` step (PR context, beside
  the Algorithm gate) and a `Spec gate self-test` step (`check-spec.test.sh`, beside the other gate
  self-tests) so the gate's own ability to go red is proven on a runner, not just locally.

- MINOR — **a spec now precedes the plan, and the kit checks it** (PR #21). The kit had a strong plan rung
  and no spec rung: `docs/agents/_templates/plan.md` opened at `## Goal` and went straight to layers and
  milestones, so requirements survived only as prose and nothing asked *what a user can do after this
  ships* or *how we will know it worked*. Measured in this repo's own artifacts: three governance plans,
  zero acceptance scenarios. `.agents/rules/spec.md` is the new rule; `docs/agents/_templates/spec.md` the
  artifact (prioritized stories each with an **independent test**, Given/When/Then scenarios, numbered
  `MUST` requirements, measurable success criteria); `plan.md` gains a `Spec:` link row.
  `scripts/check-spec.sh` refuses a structural change with no spec beside its plan **or** a spec still
  carrying `[NEEDS CLARIFICATION: …]` — legal in a draft spec, forbidden toward a plan, because an
  ambiguity that reaches implementation has already become an unreviewed guess. Canary
  `scripts/check-spec.test.sh` (14 checks) proves both directions, the exemptions, the escape hatch, the
  refuse→remedy→allow round trip, and that the gate does not match its own convention metasyntax;
  mutation-tested (removing either detection path, or the metasyntax filter, turns checks red). Wired into
  `scripts/templates/ci-verify.yml` + `pre-commit`. **Adopting repos:** the gate is additive and ships in
  the template CI; a repo with a backlog and no specs sets `SPEC_OFF=1` temporarily (stated, reviewed)
  while it folds the rung in. **Shipped** in PR #21 (squash-merged `0eca293`); the initiative is in
  `roadmap.md` -> Shipped and the plan is archived at `governance/completed/spec-before-plan/`.
- PATCH — **this repo now keeps ONE running log.** `docs/agents/worklog.md` was still the kit's own
  template stub, which says in its own body to **delete the file** when the repo keeps a
  `CHANGELOG`/`HISTORY` `[Unreleased]` section — and this repo does. Two parallel running logs is the one
  thing the doc contract forbids, and it had already cost drift: the spec-artifact line above was written
  to the stub, where `check-docs.sh` does not look (it resolves `CHANGELOG.md` first), so the landing gate
  failed the PR. The stub is deleted and its lines folded here.
- PATCH — **version resolution asks one question, in every tree.** `scripts/panoply.sh version` disagreed with
  itself: the kit source reported `unreleased` for a checkout 14 commits past its last tag, while the doctor
  `apply` copies into an adopted repo reported that tag (`v1.4.0`) because it read a canonical clone's
  *nearest ancestor* tag instead. `apply` stamped one value and the copy reported another, so `panoply.test.sh`
  failed on any machine holding a canonical clone and passed on a clean CI runner — a local-only false red in
  the one gate adopters are told to run. A version now comes from a tag only when HEAD is exactly at it
  (`describe --tags --exact-match`), so an untagged checkout is `unreleased` everywhere, and a copied doctor
  reads its own stamp instead of consulting tags at all. Tagged releases are unaffected. The canary gains a
  case that stages a canonical clone and asserts the copy agrees with the source; it is mutation-tested (the
  divergence was reintroduced and the case went red). 18/18 checks.

- MINOR — **Rejections are first-class in the step-2 list.** The plan doc's *Deletion candidates* section
  is now also the **rejections ledger**: a proposal considered and turned down is recorded there, at the
  moment the decision is made, with **what we do instead** — the one thing that stops the same idea being
  re-proposed every month, because a rejection left in a chat thread leaves no artifact to find.
  `.agents/rules/algorithm.md` step 2 states it (a rejection and a deletion are one act — both leave
  absence), the step-2 row of its step table names rejected items, and `_templates/plan.md` gains the
  "What we do instead" column. **No gate changed**: the section and its heading are already required by
  `check-algorithm.sh`, so this widens what the artifact must contain, not what the checker looks for.

- PATCH — finish the agent-agnostic neutralization pass: four prose clauses that a
  prior exact-string replacement had mangled (`README.md`, `.agents/rules/documentation.md`,
  `.agents/commands/audit-agents-setup.md`, `docs/agents/worklog.md`) now read as plain
  agent-agnostic text. No rule, command, or gate behavior changed.

- MINOR — **The Algorithm pass added as a rule module** (`.agents/rules/algorithm.md`): question every
  requirement (and make it come with a name), **delete** what you can, simplify, accelerate, automate
  last — in that order, on anything structural, code and non-code. Every plan now owes a **Deletion
  candidates** section, because deletion is the only step whose output is absence and therefore the only
  one that gets silently skipped. Wired into `workflow.md` (pre-flight), `quality-bar.md` (the prior
  question), the MIRROR preamble + read-order in `AGENTS.md`, and `_templates/plan.md`.

- MINOR — **Algorithm gate** (`scripts/check-algorithm.sh` + `scripts/check-algorithm.test.sh`): fails a
  structural change whose plan carries no step-2 artifact, passes a compliant one, exempts docs-only
  changes, and can be lifted by `ALGORITHM_OFF=1`. Six-case canary asserts both directions including the
  deny → apply-the-remedy → allow round trip. Wired into `verify.yml` (gate + self-test) and installed by
  `panoply.sh apply`, whose checklist now names the CI/pre-commit wiring.

- PATCH — `panoply.test.sh` skips loudly instead of false-redding when run outside the kit
  template (it derives its kit root from `$0`, so an adopter became its own 'kit').

- PATCH — `apply` installs a script only when absent, KEEPS and reports a repo's own edited copy
  instead of overwriting it, and replaces one only under an explicit `--force-scripts`.

- PATCH — `apply` seeds `AGENTS.md` (template only, never clobbering the repo's own hub) and installs
  `panoply.sh` + `panoply.test.sh` into the adopted repo so it can self-check; the copied doctor
  resolves the kit version from the canonical clone rather than the adopter's unrelated tags — and
  falls back to the stamp, never the adopter's tags, when no canonical clone exists (a CI runner).

- MINOR — **first-touch rule added to the MIRROR preamble** (`AGENTS.md`): an agent that finds a repo without the kit is told to adopt it as its first batch, with the `panoply.sh check` exit-code table and the apply/verify sequence. Living in the MIRROR block means every generated tool mirror carries it. Fixes the placeholder scan matching the kit's own convention metasyntax and flagging correctly-adopted repos as unadapted.

- MINOR — **the kit gains a machine surface** (`scripts/panoply.sh` + `scripts/panoply.test.sh`):
  `check` reports current / absent / partial / stale / unadapted / mirrors-drifted with distinct exit
  codes (0/10/11/12/13/14) so ANY harness — Hermes, Codex, Cursor, CI, a pre-commit hook — can gate on
  it, and `apply` seeds the deterministic half idempotently and writes a `.panoply-version` stamp
  recording which kit version the repo received. `.panoply-version` is new: previously the kit stamped
  nothing into an adapted repo, so a stale adoption was indistinguishable from a current one. The
  canary asserts all six states plus the `PANOPLY_OFF` escape hatch and the not-a-git-tree passthrough.

- MINOR — **locked dev-workflow policy encoded in the rules** (`.agents/rules/git-workflow.md`,
  `.agents/rules/workflow.md`, `.agents/rules/quality-bar.md` + regenerated mirrors): the 2026-09-29
  owner-locked flow is now doctrine every agent and every mirror carries — pre-flight before any
  work or planning; plan presented to the owner before code; the `docs/agents/` spine as the single
  plan home (one lightweight `docs/PLAN.md` allowed in small non-kit repos; root `PLAN.md` and
  GitHub Issues never); one branch per batch off fresh main, parallel writers one worktree each;
  push each batch as it completes; the STANDARD gate before merge (tests + typecheck + lint + arch
  check unfiltered in the same session, independent re-review of non-trivial work, CI green — a
  subagent self-report is not evidence); squash-merge only with delete-branch-on-merge; one open PR
  per repo at a time with owner exceptions recorded in the plan doc; code + worklog in the same
  commit; owner decisions presented as two tappable options plus a recommendation. Mirrors were
  regenerated with `scripts/sync-agents.sh`, not hand-edited.

## [1.4.0] — 2026-09-26

Agent-readiness doctrine (MINOR — additive; safe to adopt). Pruned automatically by
`/adapt-agents-setup` where the repo has no agent consumer.

- MINOR — **agent-readiness module** (`.agents/rules/agent-readiness.md`, `MODULE:agent`): dual-mode
  doctrine for apps that must work under a human UI *and* an AI agent — the three required surfaces
  (HTTP API with idempotency keys, MCP server with generated schemas, A2A agent card), BYO-LLM-key
  config via `LLM_BASE_URL`/`LLM_API_KEY`/`LLM_MODEL`, scoped non-human principals, and the trust
  rule that agent writes are attributable in the UI and reversible. Enforced by
  `scripts/check-agent-readiness.sh` (warn mode for mid-adoption) with a canary self-test
  (`scripts/check-agent-readiness.test.sh`) wired into the kit's own CI — the gate must be seen to
  fail a defective fixture before it is trusted to pass a real repo. `adapt-agents-setup.md` detects
  agent consumption and prunes the module where none exists; `ci-verify.yml` carries the step
  adopting repos get. Plan (archived): `docs/agents/governance/completed/agent-readiness-module.md`.
- PATCH — canary hardening: removed the SC2015 `A && B || C` shape from the canary so it passes
  shellcheck on both 0.11 and the older version CI runs (local silence is not CI silence); canary 3
  now asserts warn mode still *reports* rather than only that it stops blocking.
- PATCH — coverage wording: OpenCode named as an AGENTS.md-native tool in `README.md` and the
  `scripts/sync-agents.sh` header. No behavioral change and no new mirror: OpenCode reads the
  refilled `AGENTS.md` hub natively (verified in the field — the koforje consolidation audit ran
  under OpenCode bound by workspace AGENTS.md). A proposed `OPENCODE.md` mirror was evaluated and
  rejected: OpenCode does not load that filename, so the mirror would bind nothing.

### Added
- `.agents/rules/agent-readiness.md` (`MODULE:agent`) — the doctrine. Premise: **the UI is a client
  of the API, never the owner of a capability**, so a screen-only action is a capability the app does
  not have. Three required surfaces, all Interface Adapters holding zero business rules: HTTP API
  (idempotency keys, retry/fix/give-up error codes, cursor pagination, published schemas), MCP server
  (thin adapter over the same use cases, schemas generated from the API's validation schemas), A2A
  agent card (`/.well-known/agent-card.json`, stateful tasks, human-in-the-loop pauses). Plus BYO-key
  LLM config, scoped non-human principals, the visibility+reversibility trust rule, and a
  prompt-injection guardrail at the boundary.
- `scripts/check-agent-readiness.sh` — the mechanical floor: card present *and actually served*,
  idempotency on mutations, generated MCP schemas, no vendor endpoint/SDK outside its adapter,
  scoped non-human principal, and a `--since` surface-drift check. POSIX sh; `AGENT_READINESS_ENFORCE=warn`
  for mid-adoption; JSON checks SKIP loudly without jq/python3/node rather than passing silently.
- `scripts/check-agent-readiness.test.sh` — canary self-test, wired into the kit's own CI. Builds a
  fixture carrying every defect the gate claims to catch plus a compliant one; asserts fail-then-pass,
  plus warn and `--since` modes.

### Note for adopters
The kit's `verify.yml` runs the **self-test**, not the gate — panoply is a shell/doc template with no
agent surface of its own, so the gate would fail every kit PR. Adopting repos get the real step via
`scripts/templates/ci-verify.yml`. Static detection proves *presence*, not correctness: that an
idempotency mechanism exists, not that it dedupes. The judgement parts stay in the module's review
checklist and the agent-perspective smoke test it requires.

## [1.3.0] — 2026-09-02

- MINOR — queue hygiene: a task's `in-progress.d` fragment is deleted in the same PR that ships
  the code, and leftovers are retired from PR state with `phalanx-docs-reconcile.sh` (Phalanx
  ≥ 1.7.30) instead of by hand. Stated in AGENTS.md (mirrors regenerated), `docs/agents/README.md`
  and `.agents/rules/documentation.md`.

Provider-agnostic governance layer (MINOR — additive; safe to adopt).

### Added
- `scripts/check-docs.sh` — the docs landing gate: fails any commit that changes a non-markdown file
  (source, config, schema, scripts, CI) but not the worklog target in the same commit. Enforces the
  same-change update contract mechanically, provider-neutrally (runs in required CI + pre-commit), so
  no agent in any tool can land a code change without its doc update. Worklog target auto-detected
  (`CHANGELOG.md`/`HISTORY.md`, else `docs/agents/worklog.md`), overridable via `DOCS_WORKLOG`.
  Wired into `scripts/templates/pre-commit` and `scripts/templates/ci-verify.yml` (`--since origin/main`).
- `scripts/init-repo-protection.sh` — interactive branch protection setup via `gh` CLI: configures
  default branch to require PR, require `verify` check, forbid force-push, forbid direct push. Prompts
  for confirmation; falls back to manual instructions if `gh` unavailable. Wired into adapt command
  Phase 10.
- `scripts/check-expert-review.sh` — CI gate verifying expert review evidence for non-trivial PRs:
  plan.md exists, checklist.md has pending items, adr.md has new section since base, PR description
  has ≥2 persona sign-offs (Security, Performance, Maintainability, UX, or domain-specific). Trivial
  escape: PR label "trivial", commit prefix "trivial:", or 1-file ≤15-line no-schema change.
- Expert-review policy in `.agents/rules/workflow.md` and `AGENTS.md`: non-trivial changes require
  structured review with 4 default personas; evidence checked by `check-expert-review.sh` in CI.
  Conflict escalation to operator via ADR.
- Provider mirrors regenerated via `sync-agents.sh` — all mirrors in sync with updated workflow.md.

### Fixed
- **The expert-review gate's own conditions, before it enforces them for the first time.** Because the
  gate had never run (see below), its checks had never been tested against a real repo — and two of the
  four were wrong. (a) It demanded a `checklist.md` containing an **unchecked** item; surveyed across
  nine kit repos, five had no `checklist.md` at all (they keep the checklist inside `plan.md`) and would
  have been blocked from committing the moment the gate started working, one of them through a live
  local pre-commit hook. It now accepts a checklist item — checked or unchecked — anywhere under
  `docs/agents/**`, which is what "review evidence exists" actually means; requiring an OPEN item
  rewarded unfinished work. (b) The ADR check tested `[ "${1:-}" = "--since" ]` *inside* the function,
  where `$1` is the label argument, so it could never fire — removed rather than left implying
  enforcement that does not exist. (c) The persona sign-off check armed itself whenever `gh` happened to
  be authenticated, so adding a `GH_TOKEN` to any workflow would silently start requiring sign-offs
  across every kit repo at once; it now requires an explicit `EXPERT_REVIEW_REQUIRE_SIGNOFFS=1`.

- **The `verify` workflow's `Lint (shellcheck)` step had never once passed.** It ran
  `shellcheck scripts/*.sh .claude/commands/*.md` — linting markdown prose as shell, which produced
  SC2148 / SC1036 / SC2215 errors on every run, so the kit's own required check was permanently red and
  therefore useless as a merge signal. It now lints `scripts/*.sh` only, and the six real findings
  underneath are fixed: `check-plan-home.sh` dropped two `case` patterns that `*-plan.md` already
  covers (SC2221/SC2222, one of which could never match); `sync-agents.sh` replaced an
  `A && B || C` marker check with an explicit `if` (SC2015, where C can run even when A succeeds);
  `check-expert-review.sh` now prints the `reason` it had been computing and discarding (SC2034) and
  documents why `grep … | wc -l` is deliberate over `grep -c` (SC2126 — `grep -c` exits 1 on a zero
  count, which under `set -e` would abort the gate on the ordinary "no schema files" case).
- `scripts/check-expert-review.sh` called `verify_review_evidence` at lines 56 and 69 but defined it at
  line 86 — after the script's own `exit "$fail"`. A shell reads definitions in execution order, so the
  function did not exist at either call site and the definition was unreachable dead code: every
  non-trivial commit died with `verify_review_evidence: not found` and exited 1, in bash exactly as in
  dash. The definition now sits above its first use (moved verbatim, no logic change). **Every repo
  already adapted with the kit carries the broken copy and needs this file re-synced** — the gate has
  never actually run anywhere, so expect it to start enforcing the plan/checklist evidence requirement
  the first time it does.

### Changed
- **The queue is one file per task, and the only backlog.** `.agents/rules/documentation.md` now names
  `docs/agents/in-progress.d/<slug>.md` as the tactical queue — one committed fragment per task —
  instead of the shared `in-progress.md` table two open PRs collide on (the same reason the worklog
  moved to per-change fragments). `in-progress.md` becomes a generated view: read it, never edit it,
  never commit it. The fragment is also written to be DRIVEN: `status` / `order` / `req` / `risk`
  frontmatter plus a `Next step:` line, so an autonomous driver can dispatch it and a cold session can
  resume it. This closes the gap where a project carried two backlogs that could not see each other —
  this kit never mentioned `TASKS.md`, and Phalanx's loop never looked at `in-progress.md`. Phalanx
  ADR-0004 adopts the same files and the same keys. Mirrors regenerated.

- Provider mirrors are now **self-contained**: `sync-agents.sh` inlines the full `.agents/rules/*.md`
  bodies into every tool file and into `AGENTS.md`'s `PANOPLY:RULES` block (was: a header + `MIRROR`
  block + a pointer to `.agents/rules/` no non-Claude tool could follow). `AGENTS.md` carries the
  `PANOPLY:RULES` markers; `ci-verify.yml` runs `sync-agents.sh --check` so drift fails CI for every tool;
  `adapt-agents-setup.md` runs the inlining generator last (after rules are pruned) and verifies no
  mirror is a bare pointer.
- `.agents/rules/clean-architecture.md` — new module-fenced **Enforcement** gate: names the per-stack
  boundary linter (dependency-cruiser / import-linter / ArchUnit / …), the report-only→blocking ramp,
  and "CI is the binding plane"; review-checklist item 1 now points at `{{ARCH_CHECK_CMD}}`.
- `.agents/rules/documentation.md` — the four-altitude anti-redundancy table (roadmap / in-progress /
  worklog / completed-features) and the same-change update contract binding every provider.
- `.agents/rules/git-workflow.md` — module-fenced arch-boundary pre-commit gate, and the
  enforcement-plane note (the `settings.json` deny binds only Claude; server-side CI binds all tools).
- `.claude/commands/adapt-agents-setup.md` — detects the running log + provider files + arch linter,
  scaffolds roadmap/worklog, emits `AGENTS.md` + runs `sync-agents.sh`, copies the CI/pre-commit
  templates, extends the porcelain allowlist, and reports the worklog target + mirrors + manual step.
- `.claude/commands/audit-agents-setup.md` — Check 4 worklog/roadmap-currency, Check 5 AGENTS.md
  presence + deny↔guardrails sync, Check 6 "wired, not just installed", and new Check 7 (provider hub
  read-order + mirror-drift + inline-doctrine).
- `CLAUDE.md` — `@AGENTS.md` bridge, module-fenced arch-boundary command row, roadmap + worklog in
  Project Knowledge.
- `docs/agents/_templates/plan.md` — a Roadmap-initiative field, a forced **Architecture** section
  (layers/ports/DTOs/direction/swap-test), and worklog/roadmap moves in the On-ship step.
- `docs/agents/in-progress.md` — an Initiative column and the tactical→strategic roll-up note.
- `docs/agents/README.md` — read order, layout, and doc lifecycle now name roadmap + worklog.
- docs: describe the install as provider-agnostic (AGENTS.md hub + mirrors + CI), not Claude-only.

## [1.0.0] — 2026-08-19

Initial published release of the Panoply kit (`dustin-olenslager/panoply`), fetched with
`npx degit dustin-olenslager/panoply` and wired in by `/adapt-agents-setup`.

### Added
- Initial kit: `CLAUDE.md` spine, `.agents/rules/*`, `.claude/agents/*`,
  `.claude/commands/{adapt,audit,assess}-*.md`, `settings.json`, and the `docs/agents/` scaffold.
- `documentation.md` → "When to write": handoff-on-pause rule (write the exact next action where the
  next session looks first) and the "shipped-but-unlogged counts as not done" enforcement framing.
  Lifts the Frame Forge work-logging doctrine to template altitude so every repo inherits it.
- `git-workflow.md` → "Before you ship, merge, or delete a branch: prove it carries unmerged work" —
  the `git cherry` proof for squash-merged branches, delete-don't-re-merge, record-tip-SHA rollback,
  and the `git branch -d`-refuses-a-squash-merged-branch gotcha.
- `git-workflow.md` → "Repo hygiene & credentials" — verify commit identity before the first commit
  in a fresh clone; never a credential in the remote URL, never commit a secret, rotate on exposure.
- `settings.json` deny: block `git remote add/set-url` with an embedded `https://…@` credential;
  allow `git cherry` (read-only) so the new branch-verification doctrine runs without a prompt.
- `audit-agents-setup.md` → Check 4: shipped-but-unlogged detector (diff merges since the newest
  completed-log entry against the log + `in-progress.md`; flag active items with no Next step).
- `docs/agents/_templates/plan.md`: a `Next step` handoff field.
- `docs/agents/in-progress.md`: the Notes cell reframed as the active row's handoff.
- This `CHANGELOG.md` and the versioned GitHub repo it lives in.
