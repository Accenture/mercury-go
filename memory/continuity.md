# Continuity — agent-memory

> Shared ground truth for this tool's own development state.

---

## Project State

- **project:** agent-memory
- **status:** v4.43.0 — official Accenture open source in the Mercury family (graduated 2026-09-10; home `Accenture/mercury-go`, docs `accenture.github.io/mercury-go`); a vendor-neutral, no-code (markdown) shared-AI-memory + AI-enablement tool: backward memory (decay/review/archive), forward VBDI loop, cross-vendor skills layer, declarative enable/upgrade (MANIFEST reconcile), forge-aware ritual triggers (GitHub/GitLab/AzDO), the merge-scale thread layout (`memory/open-threads/`), and the stalled-thread human closure gate (`[thread-stale]` + `REVIEW.md` step 8). Detail: What's Been Built below; per-version history: `UPGRADE.md` + session logs.
- **last_enabled:** 2026-06-12
- **last_review:** 2026-12-11 | through 2026-12-11-190245
- **last_invariant_check:** 2026-12-11 | through 2026-12-11-190245 (all 6 confirmed by Eric at the review, on the review's read — no walkthrough; thread `reverify-invariants-20261211`)
- **vision:** `memory/vision.md` (north star; Blueprint gaps in Open Threads below)

## What's Been Built

**Core protocol & templates**
- `ENABLE.md` — 10-step protocol: detection (Step 2), mode selection (Step 3),
  analysis (4), generate/complete (5), bootstrap install (6), `.gitignore` install
  (7), verify (8), report (9), post-enable actions (10); version-aware Mode B
- `MIGRATE.md` — per-vendor migration protocols for 12 vendors (reached via Mode C)
- `AGENTS.md` — exact one-line universal shim to `memory/PROTOCOL.md`
- `memory/PROTOCOL.md` — dual-mode operator dispatch + internal session protocol;
  `templates/memory/PROTOCOL.md` is the installed target-only source
- `CLAUDE.md`, `GEMINI.md`, `.cursorrules`, `.windsurfrules`, Copilot bootstrap
- `templates/` — bootstrap + memory templates with `{{placeholders}}`, including
  `templates/.gitignore` (v3.1.0), `memory/decay-policy.md`, `.agent/version.md`
- `memory/` — this tool's own memory layer (dogfooded)

**Evolving-memory layer (v3.0.0)**
- `DECAY.md` (deterministic integer tier rules), `REVIEW.md` (review ritual),
  `UPGRADE.md` (in-place version ladder, operator-only), `VERSION` (semver)
- `docs/DESIGN-evolving-memory.md` (design) + `docs/assessments/` (industry-alignment baseline)
- `memory/archive/` cold storage; fact metadata footers + `## Memory References`

**v3.1.0**
- AI-infrastructure `.gitignore` propagation into enabled repos (create-or-append,
  de-duplicating, add-only)

**Governance / licensing**
- `LICENSE` (Apache-2.0), `CHANGELOG.md` (Keep a Changelog; v1.0.0–3.1.0)

**Examples**
- `examples/rust-event-bus/` — Mode A, a REAL fixture (unedited output from enabling
  `~/sandbox/rust/rust_event_bus_example`); replaced the old node-project mock
- `examples/migrated-cursor-aider-project/` — Mode C (Cursor + Aider, originals under
  `legacy/`, 3 converted sessions)
- `examples/evolving-memory-example/` — the review ritual in action (continuity
  before/after, archive, session log with Memory References)

## Supported Migration Sources (v2)

Claude Code, Cursor, Cline, Roo Code, Aider, Continue.dev, Codeium/Windsurf,
GitHub Copilot, GPT/Codex agents, Zed AI, Gemini CLI, Kiro.

## Architectural Invariants

> Hard constraints — the tool's core safety philosophy. These never decay (`core`).
> (Added 2026-06-13 when this repo adopted the evolving-memory layer.)
>
> Each invariant's `(ADR-NNNN)` tag points to its full Architecture Decision Record in
> `docs/arch-decisions/ADR.md` (rationale + trade-offs) — a **pointer for humans**. The invariant text here
> is authoritative for the agent; **don't open `docs/arch-decisions/ADR.md` to orient** — read it on demand, and
> scan it before proposing an architectural change (`memory/PROTOCOL.md` *Work from intent*, v4.42.5).

- Target-repo scope only (ADR-0001) — never read/modify/move anything outside the resolved
  target-repo root (never `~`, `~/.claude/`, Application Support, AppData, system paths)
  <!-- id: target-repo-scope-only | created: 2026-06-13 | last_used: 2026-06-18 | uses: 12 | tier: core -->
- Never delete vendor files (ADR-0002) — move originals to `legacy/<vendor>/`, preserving paths
  <!-- id: never-delete-vendor-files | created: 2026-06-13 | last_used: 2026-06-18 | uses: 8 | tier: core -->
- Never overwrite, never pick a winner (ADR-0003) — fold vendor steering under
  `## Migrated rules from <vendor>`; surface contradictions as Open Threads
  <!-- id: never-pick-a-winner | created: 2026-06-13 | last_used: 2026-06-18 | uses: 14 | tier: core -->
- No build step; agent-run (ADR-0006) — the tool itself runs no code and needs none (no install, no
  daemon). The markdown files are the product and the agent is the runtime. Optional helpers
  MAY ship — skill-bundled scripts, the operator-side reconcile twins (`scripts/`), the
  committed git-hook fragments, and the forge CI wrappers — but every one is invoked by the
  agent, vendor, git, or CI at the user's direction, never required: the no-runtime fallback
  is real (`MANIFEST.md` is walkable by hand) and nothing daemonizes. (Wording refreshed
  2026-08-22 at invariant re-verify to name the grown helper family — substance unchanged.)
  <!-- id: no-build-step-agent-run | created: 2026-06-16 | last_used: 2026-06-20 | uses: 31 | tier: core | supersedes: no-code-markdown-only | origin: 2026-06-16-002134 -->
- Upgrades are additive and non-destructive (ADR-0005) — enrich and add, never rewrite or delete —
  **except the tool's own managed built-ins** (`memory-lint`, `second-opinion`, `apply-critique`,
  `sync-adapters`, `harvest-knowledge`, `archive-fact`, `refresh-metadata`), which are re-copied (overwritten) on upgrade; that overwrite is scoped to those tool-owned files,
  and a user customizes only by forking under a new skill name (see `ENABLE.md` §5i). For everything
  the user authors, the invariant holds unchanged.
  <!-- id: upgrades-additive | created: 2026-06-13 | last_used: 2026-06-20 | uses: 22 | tier: core -->

## Key Decisions

- Originals preserved under `legacy/<vendor>/`, never deleted
- Steering content folded into `memory/instructions.md` as
  `## Migrated rules from <vendor>` sections
- History (JSONL, markdown chat logs, JSON sessions) converted to dated
  `memory/sessions/YYYY-MM-DD-HHMMSS.md` files (one per session; filename =
  persist time UTC; title = `# Session (startZ - endZ)` with full ISO 8601 ms;
  lexicographic sort = chronological sort, resolves last-session unambiguously
  across multiple contributors)
- Contradictions between vendors surface as Open Threads — the tool never picks a winner
- Three modes: Fresh Enable (A), Already Ours (B, idempotent), Migrate Vendor (C)
- Dry-run support so users can preview before committing
- **`origin` is GitHub `Accenture/mercury-go` — the official home since graduation
  (2026-09-10); assume GitHub for git ops.** agent-memory joined the Mercury family
  (Accenture open source for human–AI collaboration) by commit transfer, not GitHub repo
  transfer: full history + 23 tags + `gh-pages` pushed to `main` of the repurposed `mercury-go`
  repo (its two placeholder commits joined as unrelated history; fast-forward, nothing forced)
  — a one-time exception Eric granted for the graduation step; the tool keeps its name and its
  version. `acn-ericlaw/agent-memory` is the pre-graduation home — PR/issue links in older logs
  and threads still resolve there. **Contribution workflow for the org home from here on: PR
  required** (Eric, 2026-09-10 — "since mercury-go is an official repo, a PR is required").
  **Org-home PR and release creation need the `acn-ericlaw` account** — the Enterprise Managed User
  account is refused for `createPullRequest` and lacks the `workflow` scope for releases (2026-09-10,
  2026-09-16/17): switch, create, switch back.
  <!-- id: github-origin-mercury-go | created: 2026-09-10 | last_used: 2026-12-17 | uses: 36 | tier: active | supersedes: github-origin-git-ops | origin: 2026-09-10-152543 -->
- Git hook entrypoints dispatch ordered fragments (ADR-0007) — `.githooks/pre-commit` and
  `.githooks/post-commit` stay minimal and stable; executable `.githooks/<hook>.d/*` fragments run
  in C-locale filename order, all fragments run, and the first non-zero status is returned.
  Agent-memory owns only its `50-` fragments; differently named fragments belong to other layers
  and upgrades preserve them.
  **Unpinned by the maintainer (2026-12-09):** a fact realized by an ADR can fade, and the ADR becomes the
  authoritative source — that is the purpose of an ADR. ADR-0007 states this decision in full, so the fact
  decays by the ordinary rule again. (It was pinned `core` on 2026-09-18, after that day's review archived it
  as faded, to keep the live *what* in the per-session read path.) What prompts an agent to read the ledger
  once a fact has faded is the protocol's *Work from intent* rule (`adr-authoritative-after-fade`, ADR-0010).
  <!-- id: git-hook-fragment-dispatch | created: 2026-08-20 | last_used: 2026-12-09 | uses: 10 | tier: archive-candidate | origin: 2026-08-20-210047 -->
- **A long-stalled open thread is a signal for closure, rectified through a human gate — never
  auto-closed** (Eric, 2026-09-16; shipped v4.40.0). Unreferenced for more than
  `thread_stale_window` sessions (default 40), an unchecked thread is *stalled*: `memory-lint`
  flags it (`[thread-stale]`) and the review lists it in one closure gate (`REVIEW.md` step 8)
  where the owner closes it (undelivered items recorded as *deliberately dropped*) or re-affirms
  it under `## Memory References` — the only reset. Inspecting a stalled thread is not a use.
  Why: under competing priorities loose ends get filed in a thread and left behind without a
  trace — pinned had come to mean unexamined (mercury-composable field report); and closing a
  `(blueprint)` gap is an altitude decision, so `DECAY.md` §12 already required the human.
  **v4.41.0 (2026-09-17): a closure is declared under `## Memory References` too** — the close record is
  the completion event that starts the sweep clock; an edit or a closure is a use, inspecting alone is
  not. The v4.40.0 wording named only re-affirmation and a field session left two gate closures
  undeclared, so `refresh-metadata` read the human's decision as non-use; memory-lint check 16
  `[undeclared-reference]` now catches a fact edited without a declaration at commit time.
  <!-- id: stalled-thread-closure-gate | created: 2026-09-16 | last_used: 2026-10-04 | uses: 5 | tier: archive-candidate | origin: 2026-09-16-234024 -->
- **An id names the thing, never its kind — and an existing id is never renamed** (Eric, 2026-09-18,
  first recorded in mercury-composable; the tool's rule since v4.41.1). Every open thread lives at
  `memory/open-threads/thread-<id>.md`, so an id beginning `ot-`/`thread-`/`bp-` stutters
  (`thread-ot-…`, `thread-thread-…`) — near-universal across the family repos, and mostly the tool's
  doing: the mandated `ot-close-stalled-threads-<date>` gate id (now `close-stalled-threads-<date>`),
  this repo's own `ot-` habit, and `thread-` ids in the evolving-memory example. Renaming an existing
  id is never the fix: session logs are immutable and their `## Memory References` are
  `refresh-metadata`'s only input, so the fact would decay while live. This repo's 21 `thread-ot-…`
  files stay as they are. The `thread-` filename prefix itself is a parked backlog
  (`open-threads-filename-prefix`).
  <!-- id: id-naming-no-kind-prefix | created: 2026-09-18 | last_used: 2026-12-09 | uses: 6 | tier: archive-candidate | origin: 2026-09-18-215724 -->
- **The ADR ledger records decisions only; proposals live in an `RFC.md` register (ADR-0008)** (Eric, 2026-09-18,
  on the mercury-composable team's report; shipped v4.41.2). The protocol's old "propose a newer ADR …
  and wait for human approval" put non-decisions into the decision record — their ledger held five
  `Proposed` ADRs for decisions that had already shipped, and a withdrawn proposal has no honest ledger
  status (`Superseded` implies a successor, `Deprecated` implies it was once in force). Rule: an ADR is
  written only when a decision is accepted; work under consideration lives in the repo's proposal
  register — the tool's example is a sibling `docs/arch-decisions/RFC.md` with its own `RFC-NNNN`
  sequence (Eric chose `RFC-` over `P-` as the industry-recognised marker for a proposal open to
  comment, and the file is named after the prefix). Separate sequences: a proposal does not reserve an
  ADR number. Guidance only — nothing in the tool reads ADR status; a repo with `Proposed` entries
  resolves them once by hand (mercury holds six as of 2026-09-18). Adopted here the same day:
  `docs/arch-decisions/RFC.md` opened with RFC-0001…0004 (three from open threads, one proposing to
  formalize this rule as ADR-0008 — the maintainer's gate).
  <!-- id: adr-ledger-decisions-only | created: 2026-09-18 | last_used: 2026-12-17 | uses: 12 | tier: active | origin: 2026-09-18-230858 -->
- **The governance pair is an opt-in seed — offered once, never imposed (ADR-0009)** (Eric, 2026-09-18, RFC-0005;
  shipped v4.42.0). Sample `docs/arch-decisions/ADR.md` + `RFC.md` skeletons ship as `templates/`, but under a
  new MANIFEST policy `optional`: installed only on an explicit `--adopt <target>` (a `dir/` prefix adopts every
  optional row under it), never touched when present, listed in the dry-run for reference when absent and
  **never pending, never re-asked on upgrade**; `ENABLE.md` Step 10 offers the pair once, at enable. Why not
  `seed-copy`: it would install governance ceremony into every enabled repo ("never heavyweight") and re-offer
  the pair after a team deletes it — the "deliberately absent" shape `seed-copy` cannot express
  (`ot-seed-copy-deliberate-absence`, RFC-0002 option b, now concrete). Half the family adopted ledgers by
  hand before this existed (mercury-composable 24 ADRs + a register, mercury 18).
  <!-- id: governance-pair-optional-seed | created: 2026-09-18 | last_used: 2026-12-17 | uses: 6 | tier: active | origin: 2026-09-18-234620 -->
- **A fact consulted to make a decision is a use — declare it; a review reads for a faded fact's subject
  before archiving it** (maintainer, 2026-10-04, on the mercury-composable / mercury field report; shipped
  v4.42.1). *Relied on* = it shaped a decision (you would have decided differently without it); an edit
  or a closure is always a use, a read that shaped nothing is not. A consultation leaves no edit to the
  fact, so `[undeclared-reference]` cannot see it: the agent declares it when writing the log, and
  `REVIEW.md` step 6's *declaration gaps (facts)* read — the subject, not the id; a mention is not an
  exercise — is the backstop, the fact-level twin of step 5's thread rule. **v4.42.2 (maintainer's choice
  of RFC-0006 option c):** the read starts with the window's commits to the paths the fact names, then the
  logs — measured on this repo, the log search found 0 of 2 true sessions and the commits 2 of 2 — and
  every hit is held to the decision test, so a fact recording an event (a release shipped) is not kept
  alive by later work on the same code. **v4.42.3 (mercury-composable's field measurement):** a hub is a path
  busy over all history *and* in the window (a single window commit never makes one), the window starts at
  the full timestamp of the log before it, and a commit maps to the next log-carrying commit in history.
  Why: three in-use facts archived downstream in five weeks with
  `memory-lint` clean, and this repo's own `git-hook-fragment-dispatch` (archived 2026-09-18 although
  v4.40.1 and v4.41.0 changed its `50-` fragment in the window). RFC-0006 stays open for a path-based lint
  advisory.
  <!-- id: declare-consulted-references | created: 2026-10-04 | last_used: 2026-10-05 | uses: 7 | tier: archive-candidate | origin: 2026-10-04-162944 -->
- **A family-repo upgrade runs in a throwaway `git worktree` of `origin/main` — unconditionally, never in the
  checkout** (maintainer, adopted 2026-09-18; recorded as a Key Decision 2026-10-04). Why: in the v4.41.1
  rollout mercury-composable had an active session — a "clean, on main" snapshot went stale within a second of
  the helper's `checkout -b`, so the upgrade commit landed on that session's feature branch and swept its
  in-progress `pom.xml` edit into it (the session recovered by resetting its branch). Any family repo may have
  a live session, so the worktree path applies to all of them, every rollout. Mechanics: one worktree per repo
  on a fresh `agent-memory-v<version>` branch; reconcile with `--forge github` — it reads no forge from a
  worktree's `.git` pointer file and would otherwise treat the forge as unknown and seed the GitLab floor; the
  dry-run's remaining hook item is checked in the main checkout (`core.hooksPath=.githooks`); remove the worktree
  once the branch is pushed; after merge, delete the local branch only when its content is on `origin/main`
  (ancestry — or tree equality with the squash commit where the repo squash-merges, as mercury-composable does).
  Used at every rollout since: v4.41.2, v4.42.0, v4.42.1. Source logs: 2026-09-18-230858 (incident + rule),
  2026-09-18-215724 (`--forge github`), 2026-10-04-164714 (squash cleanup).
  <!-- id: family-upgrade-worktree-path | created: 2026-10-04 | last_used: 2026-12-17 | uses: 11 | tier: active | origin: 2026-10-04-165030 -->
- **Once its fact has faded, the ADR is the authoritative source; the ledger is scanned before an
  architectural change (ADR-0010)** (maintainer's ruling, 2026-12-09, on a contributor's report — issue #25;
  RFC-0007 option a; shipped v4.42.5). A Key Decision that an ADR formalizes is not exempt from decay: it fades
  and is archived like any other fact, with no pointer line left behind — "this is the purpose of an ADR".
  Invariants still never decay. The ledger is not a session-start read, so the protocol (*Work from intent*)
  has the agent scan it before proposing an architectural change — a new or changed Key Decision or
  Architectural Invariant, the design of a feature that may change the architecture, or anything else that
  would warrant an ADR; routine work such as a bug fix is not a trigger (the maintainer's line). It reads
  headings and status first, then the entries in the area, plus the register's open proposals. A change that
  conflicts with an accepted ADR proposes a superseding one. A fact that fades this way keeps its `(ADR-NNNN)`
  number: `archive-fact` reads the ledger's `formalizes:` links and guarantees it in the archive index line.
  An entry's Abstract stands on its own and gives the overall context; `DECAY.md` §10 checks a new fact
  against accepted ADRs; the review names each handover in its summary. Set aside: keeping tagged facts from
  fading, or leaving a pointer line (every ADR a permanent per-session cost) — a human can still pin one
  decision `tier: core`. No `memory-lint` check detects an architectural proposal. **A ledger header that says
  "read on demand" stays valid** (maintainer, 2026-12-09, at the family rollout): the trigger defines the
  demand, so an adopted ledger's header needs no edit.
  <!-- id: adr-authoritative-after-fade | created: 2026-12-09 | last_used: 2026-12-17 | uses: 5 | tier: active | origin: 2026-12-09-182445 -->
- **The ADR ledger lists only the decisions in force (ADR-0011); a superseded or deprecated ADR moves to a
  sibling `ARCHIVE.md`** (maintainer, 2026-12-17; in the tree as v4.43.0). In a larger project ADRs are superseded
  regularly, and under the earlier rule — a replaced entry stays in place with its `Status` updated — the
  ledger grew with every replacement. Now an entry whose decision no longer holds (superseded; or deprecated:
  expired or invalidated) has its `Status` updated and moves, whole, to `docs/arch-decisions/ARCHIVE.md` in
  the same change: moved, never deleted, its number never reused. The archive is a third `optional` row,
  adopted with the governance pair; it is read on demand and is not part of the scan before an architectural
  change. `archive-fact` reads the archive's `formalizes:` links too, so a fact whose ADR has moved keeps its
  number — listed apart, not as a handover. Existing adopters take it by a Semantic step: adopt the archive,
  move the entries no longer in force whole (repairing links that now cross the two files), and change the
  ledger's own lifecycle sentence by hand
  (an `optional` row is never re-copied). An `Accepted` entry that a later ADR only amends stays, and so does
  a `Proposed` one. The `RFC.md` register is unchanged. The maintainer accepted these choices the same day
  and the rule is formalized as ADR-0011. Here: ADR-0004 moved.
  **At the family rollout (2026-12-17)** both family repositories that keep a ledger turned out to package it
  into a snapshot whose test fails on a relative link to a page the snapshot does not carry. Carrying the
  archive there is a change to the repository's own files, which an upgrade does not make. So the upgrade left
  the ledger step as an open thread in each (`adr-ledger-archive-move`), and the rung now has the agent search
  the whole repository, and its memory, for what reads the ledger before moving anything. **The step was done
  the same day as each repository's own change, on the maintainer's word:** mercury-composable #742 and mercury
  #462 carry `ARCHIVE.md` in the snapshot's file lists, move the superseded entries (three and one) with the
  links repaired, and close the thread. Each snapshot test was run both ways: it passes with the archive in the
  lists and fails on the broken link without it. The three family repositories that keep a ledger now follow
  the rule; the two language packs keep none.
  <!-- id: adr-ledger-in-force-only | created: 2026-12-17 | last_used: 2026-12-17 | uses: 3 | tier: active | origin: 2026-12-17-180254 -->

## Open Threads

> Open Threads live **one per file** in `memory/open-threads/` (`thread-<id>.md`;
> filename = the thread's fact id) so concurrent thread work never merge-conflicts
> (v4.39.0 — `docs/DESIGN-merge-scale.md`). List that directory to see them; unchecked
> `- [ ]` threads are the live workstreams and never decay. Mark a completed thread
> `- [x]` in its file and leave it — the review sweeps it to the archive once older than
> `archive_window` sessions. Don't archive by hand. See `.agent/schema.md`.


## User Preferences

- Never expose the user's absolute home path (`/Users/<name>/…`) in file content —
  use `~`-relative paths. (Stated 2026-06-12; now enforced in ENABLE.md Step 5b +
  schema `repo:` guidance, and flagged by `memory-lint` `[secret-material]` since v4.33.0.)
- Any secrets — PII and credentials — must be redacted from session memory, never
  committed. (Stated 2026-08-13, after a client-side DLP catch; enforced via the
  `memory/PROTOCOL.md` redaction rule + `memory-lint` `[secret-material]`, v4.33.0.)
