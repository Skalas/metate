# metate

> *Metate* — the Mesoamerican grinding stone, worked with a *mano*. The same
> stone grinds whatever you put on it: *maíz* into *masa*, seeds and chiles into
> *mole*, cacao into chocolate — raw material into something finished through
> patient, repeated passes. Here, the one stone that grinds *any* codebase into
> shipped work, one ceremony at a time — and is set up again for the next batch.

A portable, codebase-agnostic **development pipeline** for agent harnesses (Claude Code,
Codex, Cursor, Grok) — the *ceremonias de metate*. Five ceremonies, each a skill; build owns
the implementer session (round 0 writes, rounds 1–3 review).

```
metate-scope → metate-start → metate-build → metate-verify → metate-ship
   0               1              2               3              4
```

It's a loop: `metate-ship` writes the next-sprint pointers that `metate-scope` reads
to open the next cycle — with **you** as the stop-condition between iterations.

## Harness-first model

**The orchestrator is whichever agent harness you open.** There is no standalone bash driver —
you invoke each stage as a skill (`metate-build`, `metate-start`, …) and the harness executes
the playbook.

Two **swappable roles** (independent config in `.metate/profile.yml`):

| Role | Config | Adapter table |
|------|--------|---------------|
| **Reviewers** (3 lenses) | `build.reviewer.backend` (+ optional per-lens overrides) | `metate-build/REVIEWERS.md` |
| **Implementer** (only writer) | `implementer.backend` | `metate-build/IMPLEMENTERS.md` |

Cross-harness spawn is the point: a Claude Code session can orchestrate three `codex exec`
reviewers and a `cursor-agent` implementer. The implementer's **build session is resumed across
review rounds** so it keeps the rationale behind its own code.

**Soft enforcement:** reviewers report findings; the orchestrator adjudicates findings and routes
fixable ones to the implementer. There is no sandbox/read-only hard boundary — use on **trusted**
branches only. A diff that modifies the review engine's own instruction files (lens prompts,
`prompt-clause`, `SKILL.md`) can subvert its own review; never run review on an untrusted branch.

## Quickstart

One backend end-to-end (Cursor orchestrator + Cursor implementer — the simplest path):

```bash
# 1. Install skills (user-level) and init the project
curl -fsSL https://raw.githubusercontent.com/Skalas/metate/main/install.sh | bash -s -- --user
cd your-repo && metate-init

# 2. In your harness, run the `metate` wizard skill — it detects fastGate/shipGate from the
#    repo's real tooling and fills reviewFocus + backends with you (gates ship as fail-loudly
#    placeholders until then). Defaults: build.reviewer.backend: claude, implementer.backend: cursor

# 3. Run ceremonies in order inside Cursor (invoke each as a skill):
#    metate-scope → metate-start → metate-build → metate-verify → metate-ship
```

For **cross-harness** review (e.g. codex reviewers + cursor writer), set in the profile:

```yaml
build:
  reviewer:
    backend: codex
implementer:
  backend: cursor
```

Then `metate-build` fans out per `REVIEWERS.md` and resumes the implementer per `IMPLEMENTERS.md`.

## The ceremonies

Start with **`metate`** — the entry-point skill that orients you, fills
`.metate/profile.yml` with autodetected defaults on first run, and routes you to the
right stage. The five stage skills do the actual work:

| # | Skill | What it does |
|---|---|---|
| 0 | `metate-scope` | the pre-plan: survey signals, **read the situation**, rank candidates within posture by kind (sprint · decision · spike · retire · process), **you pick**, write the plan doc start consumes |
| 1 | `metate-start` | read handoff docs, triage tech debt, fix sprint mode, file the issue ledger (T-rows, or a `C1` tracking issue for a non-sprint kind), cut the branch |
| 2 | `metate-build` | round 0: resumable implementer session, layers, fast gate; rounds 1–3: parallel reviewers → route fixes → resume the same session → re-gate |
| 3 | `metate-verify` | e2e/smoke bound to the DoD matrix (or the completion condition for a non-sprint kind); walk open human gates (when configured); capture pre-existing failures as signals |
| 4 | `metate-ship` | close-out docs, optional release proposal, bisectable commits, ship gate, PR, merge, tag |

## Architecture: skills vs profile

```
skills (generic, install once)        .metate/profile.yml (per-repo, versioned)
├─ metate-scope/                        ├─ fastGate / shipGate
├─ metate-start/                        ├─ build.reviewer.backend / implementer.backend
├─ metate-build/                        ├─ reviewFocus
│   ├─ SKILL.md      (round 0 + review) ├─ scope / start / verify / ship
│   ├─ REVIEWERS.md  (reviewer CLIs)    └─ .metate/session.json · signals.json · techDebtFile
│   ├─ IMPLEMENTERS.md (writer CLIs)
│   └─ bootstrap.sh
├─ metate-verify/ · metate-ship/
```

Nothing project-specific lives in the skills. Porting = `bootstrap.sh` + editing the profile.

## Prerequisites

- **git** — required.
- An **implementer CLI** — `cursor-agent` · `codex` · `claude` · `grok` · `gemini`.
- **[codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** — **required**.
  Install once:

  ```bash
  curl -fsSL https://raw.githubusercontent.com/DeusData/codebase-memory-mcp/7824e505c192023a21b3e90bcb98ca6210629b64/install.sh | bash
  ```

## Install

**From GitHub:**

```bash
curl -fsSL https://raw.githubusercontent.com/Skalas/metate/main/install.sh | bash -s -- --user
cd your-repo && metate-init
```

**From a local checkout:**

```bash
./install.sh --user    # or --project /path/to/repo
```

Skills install to **both** `.claude/skills` and `.agents/skills`. That is not duplication:
Claude Code reads only the first, Codex only the second, and Grok and Cursor read either — so
two copies is the minimum that covers four harnesses (probed 2026-09-08; matrix in
`install.sh`). With `--user` they are global. `--project` vendors them into the
repo instead, tracked, as a deliberate version pin.

Two Cursor artifacts are **irreducibly per-project** — Cursor reads neither from a user-level
location (`.cursor/rules/codebase-memory.mdc`, and `.cursor/agents/metate-*.md`, whose custom
`subagent_type` names resolve only from the project directory). `metate-init` installs both and
**always refreshes them from source**, so they cannot sit stale and there is no flag to remember.

## Updating

```bash
./install.sh --update --user   # skills, for every repo
metate-init                    # per repo: refreshes the two Cursor artifacts (no flag needed)
```

Profile reconciliation is handled by the `metate` wizard skill (Step 2b).

When `~/.hermes/skills` exists, `--user` also syncs the skills into
`~/.hermes/skills/autonomous-ai-agents` (and `make drift` checks that copy).

## Forensic round receipt

Review rounds are written by `skills/metate/lib/round.sh`, never by hand: `record` turns raw
reviewer JSON into `rounds[]` (deterministic `R<n>-<i>` ids, failed lenses, artifact hashes,
and the reviewed tree's `codeTreeSha` + `patchId`); `adjudicate` sets dispositions; `prompt`
assembles `reviewFocus` + the Code Discovery clause for headless makers and reviewers.
`skills/metate/lib/dod.sh receipt "$SPRINT/dod.json" <base>` fails closed unless the final
round passed with every lens (including both `correctness` and `security`), has no undeclined
blocker, and still matches the working tree (docs-only edits and clean rebases pass). `metate-init` installs a `pre-push` hook that runs
it on sprint branches. See [ADR-0005](docs/adr/0005-forensic-round-receipt-and-hermes-sync.md).

**Hotfix / docs-only entry.** A scoped hotfix skips `metate-scope`/`metate-start`: cut
`hotfix-<slug>`, write a minimal `dod.json` (real `command` rows, no `tracker`), then run
build → verify → ship unchanged; `ship.sh can-chain` refuses to chain sprints off a tracker-less
`dod.json`.
Docs-only changes (`docs/`, `README.md`, root `CHANGELOG.md`) are a plain PR without Metate.
`round.sh cross-family` warns when the implementer and any reviewer lens share a model family
(`cursor` counts as unknown); with `build.requireCrossFamily: true` it, and `round.sh record`,
fail closed.

## Autonomous ship and milestone pillars

`skills/metate/lib/ship.sh` makes the last mile deterministic:

- `ship.sh wait-and-merge <PR> [base]` checks that the tree is clean, that `HEAD` matches the
  PR head and that the receipt passes. It then waits for CI to go green: CheckRuns must exist
  when the repo has workflows, any failed check exits 1 and a timeout exits 2. The merge runs
  `--merge --match-head-commit` (never squash). It retires the session files and returns to the
  base branch, or detaches at `origin/<base>` in a linked worktree. Re-running is idempotent.
- `ship.sh next-in-pillar [docs/pillars.yml]` reports the active milestone pillar, its pending
  `exit_invariants`, completed pillars and the next planned one as JSON. An unknown status
  fails closed.
- `ship.sh can-chain <dod.json> [pillars.yml]` exits 0 only when a `dod.json` row has a
  `tracker` and the active pillar still has pending invariants. This is step 10's chain gate.

Two profile switches, both `false` by default:

- `ship.autoMerge: true` lets metate-ship merge through `wait-and-merge` without asking.
- `ship.chainSprints: true` sends a merged sprint straight on to scope → start for the next
  pending pillar invariant, with no pause for a pick or for issue confirmation.

## First run — profile decisions

`metate-init` scaffolds the profile; the `metate` wizard skill fills it with you:

1. **`reviewFocus`** — your real invariants (the highest-value field).
2. **`build.reviewer.backend`** + **`implementer.backend`** — see `REVIEWERS.md` / `IMPLEMENTERS.md`.
3. **Gates** — `fastGate` / `shipGate`, detected by the wizard from the repo's real tooling.
4. **`start`**, **`verify`**, **`ship`** — project-specific commands and deliverables.

Then run ceremonies in order inside your harness.

### Graph-augmented review

When `codebaseMemory.enabled: true` (default), reviewers prefer the knowledge graph and the loop
re-indexes between rounds. Set `enabled: false` to opt out.

## Adding a backend

- **Reviewer:** add a row to `metate-build/REVIEWERS.md` (typed JSON fan-out).
- **Implementer:** add start/resume commands to `metate-build/IMPLEMENTERS.md`.

## License

MIT

## Doc-as-Code gate

`make verify` requires contract changes (`*.schema.json`, `profile.template.yml`,
`sources/`, or `skills/metate/lib/`) to include a corresponding documentation update
under `docs/` or in the root `README.md`. Deleted documentation does not count;
stage new documentation before running the gate. The check enforces co-change;
reviewers must still verify that the documentation describes the changed contract.

The diff runs from the merge base of the PR target and `HEAD` through the tracked
working tree, including committed, staged, and unstaged changes. The target is
`METATE_DOC_BASE`, else CI's `GITHUB_BASE_REF`, else `main`.

A plain branch name resolves to `origin/<branch>` when that remote-tracking ref
exists, because the PR merges into the remote target and a same-named local branch
may be stale — this is also the only form an Actions checkout carries. `HEAD`, a
commit sha, and any revision expression are used verbatim. Fetch the target and
enough history to resolve its merge base first; an unresolvable base fails the gate.
On `main`, set `METATE_DOC_BASE` to the pre-change commit to validate an already
merged change.
