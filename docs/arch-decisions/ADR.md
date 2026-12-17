# Architecture Decision Records (ADR)

> **For humans.** This is the project's governance-facing log of significant, durable
> **architecture decisions** — one decision per entry, with its rationale and the
> trade-offs it accepts. It is read **on demand**, not part of the per-session agent
> read path, so it adds **zero default token cost** (the same footing as
> `docs/DESIGN-*.md`); an agent scans it before proposing an architectural change
> (v4.42.5). **Proposals are not ADRs:** work under consideration lives in the sibling
> register `RFC.md` (`RFC-NNNN`, its own sequence) and reaches this ledger only on acceptance (v4.41.2).
> **Only decisions in force are listed here:** an entry that is superseded or deprecated moves
> to the sibling `ARCHIVE.md`, which keeps the history (ADR-0011, v4.43.0).

## What an ADR is (and is not)

An ADR records *why* a load-bearing architectural choice was made — the kind of
decision that is expensive to reverse and that a newcomer or auditor needs the
reasoning behind. It is the **Design** altitude of the VBDI loop made durable
(`docs/DESIGN-vbdi-lifecycle.md` §4): Current State → Vision → Blueprint → **Design**
→ Implementation → Feedback.

**Map, don't duplicate.** While its fact is live, the constraint text stays in
`memory/continuity.md` (`## Architectural Invariants` / `## Key Decisions`) — that is the
*what* that holds *now*, carries an `id`, and is read every session — and the ADR is the
durable *why*: context, alternatives, and consequences. They cross-link: `formalizes:` here
points to the continuity `id`, and each invariant/decision carries a visible `(ADR-NNNN)` tag
in its title (a pointer for humans — on its own **not** a cue for the agent to open this
file). The two never compete: a change to the decision supersedes both.

**After the fact fades, this ledger is the authoritative source (ADR-0010, v4.42.5).** An
invariant never decays, but a Key Decision that an ADR formalizes fades and is archived like
any other fact, carrying its `(ADR-NNNN)` number into the archive; from then on the accepted
ADR states the decision — that is the purpose of an ADR. So an entry's **Abstract stands on
its own** (it gives the overall context: what was decided and its scope, complete without the
fact), and an agent scans this ledger — headings and status first, then the entries in the
area, plus `RFC.md` for open proposals — **before proposing an architectural change**: a new
or changed Key Decision or Architectural Invariant, the design of a feature that may change
the architecture, or anything else that would warrant an ADR. Routine work such as a bug fix
is not a trigger. A change that conflicts with an accepted ADR proposes a superseding one.

## Lifecycle (mirrors `DECAY.md` §9)

- **Status:** `Accepted` → `Superseded` / `Deprecated`. An entry is written only when a decision
  is accepted (v4.41.2); work under consideration would live in a sibling `RFC.md` register with
  its own `RFC-NNNN` ids, never here as `Proposed` — a withdrawn proposal has no honest ledger status.
- **In force here, history in `ARCHIVE.md` — never deleted (ADR-0011, v4.43.0).** A decision
  that no longer holds is **superseded** (replaced by a newer ADR) or **deprecated** (expired or
  invalidated: no longer relevant, not replaced). Its `Status` is updated and the entry
  moves, whole, to the sibling `ARCHIVE.md` in the same change. So this ledger lists only
  the decisions in force, and stays short enough to scan however often decisions are
  replaced; the archive keeps the history.
- To supersede: add a new ADR with `Supersedes: ADR-NNNN`, set the old one to
  `Status: Superseded by ADR-NNNN`, and move the old one to `ARCHIVE.md`.

## Format

```
## ADR-NNNN — <Title>
**Status:** Accepted · **Date:** YYYY-MM-DDThh:mm:ss.mmmZ · **Serves:** <vision-id>
<!-- id: adr-NNNN | status: accepted | formalizes: <continuity-id> -->

**Abstract.** One paragraph giving the overall context: what was decided and its scope —
complete on its own.

**Rationale.** Why this, why now, the alternatives weighed, **and the consequences /
trade-offs** the decision accepts.
```

- **Numbering** is monotonic (`ADR-NNNN`) and a number is never reused — a gap here is an
  entry in `ARCHIVE.md`; entries are listed **newest first**.
- **Date** is the persist-time UTC ISO 8601 stamp (the session-log convention) at the
  moment the decision is recorded.

> **Seed note.** ADR-0001…0006 were seeded **2026-06-20** from the five standing
> `## Architectural Invariants` in `memory/continuity.md`, **plus the superseded
> `no-code-markdown-only` decision** (ADR-0004, since moved to `ARCHIVE.md`) that ADR-0006
> replaced; each `Date` is the original *decision* date (day granularity — the precise
> instant predates this log).

---

## ADR-0011 — The ledger lists only the decisions in force; a superseded or deprecated ADR moves to `ARCHIVE.md`
**Status:** Accepted · **Date:** 2026-12-17T18:09:09.000Z · **Serves:** vision-agent-memory
<!-- id: adr-0011 | status: accepted | formalizes: adr-ledger-in-force-only -->

**Abstract.** The ADR ledger, `docs/arch-decisions/ADR.md`, lists only the decisions in force. An entry
whose decision no longer holds — superseded by a newer ADR, or deprecated (expired or invalidated: no longer
relevant, not replaced) — has its `Status` updated and moves, whole, to the sibling
`docs/arch-decisions/ARCHIVE.md` in the same change. An ADR is never deleted and a number is never reused, so
a gap in the ledger's numbering is an entry in the archive. The archive is the ledger's second file: it ships
as an `optional` skeleton adopted with the governance pair, is read on demand, and is not part of the scan an
agent makes before proposing an architectural change — that scan reads the ledger and the register's open
proposals. A fact that an archived ADR formalizes still carries the ADR's number into the memory archive,
which `archive-fact` guarantees by reading the `formalizes:` links of both files; it is not a handover,
because that decision is no longer in force. A repository that already keeps a ledger takes the rule through
one upgrade step, which adds the archive and moves the entries no longer in force, whole. The proposal
register is unaffected. The rule lives in the protocol's *Work from intent*, in the schema, and in the ledger
and archive skeletons.

**Rationale.** The maintainer's request (2026-12-17): in a larger project ADRs are superseded regularly, and
the ledger should hold the active ADRs while an archive keeps the history. Under the earlier rule a replaced
entry stayed in place with its `Status` updated. That kept the history in one file, but the ledger grew with
every replacement: the decisions that hold sat among those that do not, a reader had to check each entry's
status to learn what the project is committed to, and the scan before an architectural change (ADR-0010) read
more each time. Alternatives weighed: leave replaced entries in place (the earlier rule — the cost above, and
it grows with the project); leave a one-line pointer in the ledger for each moved entry (rejected — the ledger
would again list decisions that are not in force, and the successor's `Supersedes:` line and the gap in the
numbering already point to the archive); make the archive part of the scan before an architectural change
(rejected — the scan exists so that a change does not conflict with a decision in force, and reading the
history each time returns the cost the move removes); install the archive in every enabled repository
(rejected — governance is offered, never imposed, ADR-0009; it is an `optional` row adopted with the pair);
leave existing adopters to move their entries by hand whenever they choose (rejected — the protocol would
describe a ledger that most adopters do not have; one upgrade step makes the move once, and it only moves
text, as the 4.16.0 relocation of the ledger did); keep `archive-fact` reading the ledger alone (rejected — a
superseded fact is usually archived after its ADR has moved, and its index line would lose the number
ADR-0010 guarantees). **Trade-offs:** two files to keep in step, and a supersession is a larger change than a
status edit; a link between an archived entry and the ledger crosses two files and is repaired when the
entry moves, in both directions; a repository whose own build packages the ledger or checks its links must
carry the archive there before an entry can move, which is a change to its own files that an upgrade does not
make (found at the family rollout: the upgrade leaves such a ledger alone and opens a thread); a deprecated
entry leaves no line in the ledger, only a gap in the numbering; the archive is outside the scan, so a proposal that repeats a dropped approach is caught
only when someone opens the archive; on upgrade the agent judges which entries are no longer in force — an
`Accepted` entry that a later ADR only amends stays, and so does a `Proposed` one; and an adopted ledger is an
`optional` row that an upgrade never re-copies, so its own lifecycle sentence is changed by hand. The
maintainer stated the rule, and the choices above were proposed in the conversation and accepted there on
2026-12-17, so there is no register entry. Shipped in v4.43.0.

## ADR-0010 — Once its fact has faded, the ADR is the authoritative source; the ledger is scanned before an architectural change
**Status:** Accepted · **Date:** 2026-12-09T18:23:13.000Z · **Serves:** vision-agent-memory
<!-- id: adr-0010 | status: accepted | formalizes: adr-authoritative-after-fade | proposed-as: RFC-0007 -->

**Abstract.** A Key Decision that an ADR formalizes is not exempt from decay: it fades and is archived
like any other fact, no pointer line is left in `continuity.md`, and from then on the accepted ADR is the
authoritative statement of the decision. Architectural Invariants are unaffected — they never decay. A
fact that fades this way carries its `(ADR-NNNN)` number: in its title while live, and in its archive
index line afterwards, which `archive-fact` guarantees from the ledger's `formalizes:` link. The ledger is
not a session-start read, so an agent scans it before proposing an architectural change — a new or changed
Key Decision or Architectural Invariant, the design of a feature that may change the architecture, or
anything else that would warrant an ADR. Routine work such as a bug fix is not a trigger. The agent reads
headings and status first, then the entries in the area, together with the proposal register's open
entries. A change that conflicts with an accepted ADR proposes a superseding ADR, whether or not the fact
it formalizes is still live. An entry's Abstract therefore stands on its own and gives the overall
context, and a review names each such handover in its summary. The rule lives in the protocol's *Work
from intent*, in the tool's copy and in the copy installed into every enabled repository.

**Rationale.** A contributor reported (issue #25) that a settled decision is rarely referenced again, so
its Key Decision fades and the review archives it together with its `(ADR-NNNN)` tag; afterwards nothing
in the session-start read path pointed to the ledger, and an agent could propose a change that conflicts
with an accepted ADR without having read it. The tool's text made the gap wider than reported: the tag
was documented as a pointer for humans and not a cue to open the ledger, the write-time contradiction
check scanned live facts only, and supersession was keyed on a tagged fact that no longer existed. The
maintainer's ruling set the frame: a fact realized by an ADR can fade and the ADR becomes the
authoritative source — that is the purpose of an ADR. The maintainer also fixed the trigger as an
architectural change, feature design that may change the architecture included and routine work excluded,
and required that a fact which fades this way keep its ADR number. Alternatives weighed: the review keeps
tagged facts from fading, or leaves a one-line pointer behind (rejected — every ADR becomes a permanent
per-session cost, which is what an on-demand ledger exists to avoid; a human can still pin one decision
`core`); a default rule in the `instructions.md` template (rejected — that file is generated once at
enable and is the team's own afterwards, so the rule would reach new repositories only); leaving each team
to add its own rule (rejected — each finds the gap by losing facts); relying on the reviewer to keep the
number in the index line (rejected — the derived line is the first 90 characters of the fact, and a tag on
a title's second line is lost). The protocol was chosen because it is the one tool-owned file in every
session's read path and a Semantic step carries its text to existing adopters. **Trade-offs:** one more
conditional paragraph in a file every session reads; an extra read at each architectural proposal, bounded
by scanning headings before entries; the trigger relies on the agent recognising an architectural change,
with no mechanical check behind it; `archive-fact` becomes the first helper to read the ledger (its
`formalizes:` links only, never an entry's status); and an adopted ledger's header is an `optional` row
that an upgrade never re-copies, so it keeps its own wording — which stays valid where it says the ledger is
read on demand, because the trigger defines the demand. Proposed as RFC-0007 and accepted by
the maintainer as its option (a).

## ADR-0009 — The governance pair is an opt-in seed: offered once, never imposed (the `optional` policy)
**Status:** Accepted · **Date:** 2026-09-18T23:50:01.095Z · **Serves:** vision-agent-memory
<!-- id: adr-0009 | status: accepted | formalizes: governance-pair-optional-seed | proposed-as: RFC-0005 -->

**Abstract.** The tool ships sample `docs/arch-decisions/ADR.md` and `RFC.md` skeletons, but installs
them only when a team asks: a seventh MANIFEST policy, `optional`, whose row is copied only on an explicit
`--adopt <target>`, is never touched when present, and is listed for reference when absent without ever
counting as pending work. The fresh enable offers the pair once (`ENABLE.md` Step 10); an upgrade never
re-asks. Governance is offered, never imposed.

**Rationale.** Two field repos had adopted an ADR ledger by hand, so a canonical starting shape has
real demand — but the ledger is documented as opt-in and the Vision names "never heavyweight" as a
non-goal. The obvious mechanism, a `seed-copy` row, was rejected: it installs the pair into every enabled
repo, and because `seed-copy` copies whenever the target lacks the file, it re-offers the pair on every
upgrade after a team deletes it — the "deliberately absent" hazard RFC-0002 records from the waiver-file
incident. Alternatives weighed: `seed-copy` (fast, but ceremony everywhere and re-offers after deletion);
no templates at all, with the tool's own files as the reference shape (leaves every adopting team to copy
and generalize by hand); an `optional` policy scoped to guidance-only seeds (chosen — it is RFC-0002's
option (b) made concrete, and the pair is its first use). Design points: `--adopt` is explicit and
repeatable, a `dir/` prefix adopts every optional row under it, an unmatched path is refused, and absent
optional rows are excluded from the pending count so convergence is unaffected. The skeletons are
project-neutral with no placeholders, so the mechanical copy is complete. **Trade-offs:** one more policy
for operators to know, a `[notes]` line per unadopted row on every dry-run (reference, by design), and the
question of which existing `seed-copy` rows should migrate to `optional` is deliberately left open in
RFC-0002. Proposed as RFC-0005 and promoted at the maintainer's gate once the design was implemented.

## ADR-0008 — The ADR ledger records decisions only; proposals live in the RFC register
**Status:** Accepted · **Date:** 2026-09-18T23:20:13.067Z · **Serves:** vision-agent-memory
<!-- id: adr-0008 | status: accepted | formalizes: adr-ledger-decisions-only | proposed-as: RFC-0004 -->

**Abstract.** An entry is written into this ledger only when a decision is accepted. Work under
consideration lives in the sibling register `RFC.md`, with its own `RFC-NNNN` sequence; a proposal
does not reserve an ADR number, and it resolves either by promotion (the ADR is written and the
register keeps a pointer) or by withdrawal (recorded with the reason). Nothing here ever carries a
`Proposed` status. Superseded/Deprecated handling is unchanged — that is the post-decision stage.

**Rationale.** A ledger's value is that it is an immutable journey of decisions: a reader can tell
what the project committed to, and when, without checking each entry's status. The prior guidance
("propose a newer ADR … and wait for human approval") named only this file, so a literal reading
wrote non-decisions into the decision record. In the field (mercury-composable, 2026-09-18) five ADRs
sat at `Status: Proposed` for a month for decisions that had already shipped, and a withdrawn
proposal had no honest status at all — `Superseded` implies a successor, `Deprecated` implies it was
once in force. Alternatives weighed: keep `Proposed` inside the ledger and rely on discipline to flip
it (the field-tested failure: nothing in the protocol says to come back); no register at all, with
proposals living only in conversation and Open Threads (loses the reasoning — options and trade-offs —
that a later reader needs to judge a decision, and gives a reshaped proposal no place to be revised);
a register named by the repo (chosen as the *portable* form: the protocol mandates the rule, not the
filename, and names `RFC.md` only as the example). `RFC-` over `P-` because it is the
industry-recognised marker for a design proposal open to comment and the RFC → ADR pairing is the
established pattern. **Trade-offs:** one more on-demand file and two sequences to keep straight;
promotion adds a copy step (the accepted form is written into the ledger, the register keeps a
pointer). The cost buys the property the ledger exists for. Proposed as RFC-0004 and promoted at the
maintainer's gate the same day — the first proposal to travel the path it describes.

## ADR-0007 — Git hook entrypoints dispatch ordered fragments
**Status:** Accepted · **Date:** 2026-08-20T21:00:47.000Z · **Serves:** vision-agent-memory
<!-- id: adr-0007 | status: accepted | formalizes: git-hook-fragment-dispatch -->

**Abstract.** The committed `.githooks/pre-commit` and `.githooks/post-commit` files are stable,
minimal dispatchers. Hook behavior lives in executable `.githooks/<hook>.d/*` fragments that run
in deterministic C-locale filename order. Every fragment runs; the dispatcher returns the first
non-zero status. Agent-memory owns only its managed `50-` fragments, leaving ordered before/after
slots for other hook layers.

**Rationale.** Single-file hooks made unrelated automation compete for one entrypoint: an install
or upgrade could overwrite another layer, and embedded behavior was difficult to exercise in
isolation. Alternatives were a shared sourced library (one more load-bearing indirection and shared
shell state), stop-on-first-failure dispatch (later independent checks lose their report), or
delegating composition to a vendor-specific hook manager (adds a dependency and weakens
portability). Executed fragments isolate shell state while preserving Git's native status contract;
running all fragments maximizes diagnostics, and returning the first failure keeps the result
deterministic. **Trade-offs:** ordering becomes a filename convention, executable bits are part of
the contract, and all pre-commit fragments run even after the commit is already destined to fail.
The small cost buys composability, additive upgrades, and direct CI testability without a daemon or
third-party manager.

## ADR-0006 — No build step; the agent is the runtime
**Status:** Accepted · **Date:** 2026-06-16 · **Serves:** vision-agent-memory · **Supersedes:** ADR-0004
<!-- id: adr-0006 | status: accepted | formalizes: no-build-step-agent-run | supersedes: ADR-0004 -->

**Abstract.** The tool itself runs no code and needs none — no install, no daemon, no
build/lint/test step. The markdown files *are* the product and an AI agent is the
runtime. A skill MAY bundle optional helper scripts (e.g. `memory-lint`), but those are
invoked by the agent/vendor at the user's direction — **never executed by the tool**.

**Rationale.** Maximizes portability and vendor-neutrality: any agent, on any machine,
can read and act on the files with zero setup, and a human can audit the whole system by
reading it. This supersedes **ADR-0004** (the earlier *"no-code, markdown-only"* framing),
which was too absolute once optional helper scripts appeared — the principle is *the tool
runs nothing*, not *no script may exist*. **Trade-off:** the determinism a compiler or test
gate would provide must instead come from convention + the optional verifier skills
(`memory-lint`) + human review; correctness leans on the agent reading carefully rather
than on a build gate.

## ADR-0005 — Upgrades are additive and non-destructive
**Status:** Accepted · **Date:** 2026-06-13 · **Serves:** vision-agent-memory
<!-- id: adr-0005 | status: accepted | formalizes: upgrades-additive -->

**Abstract.** In-place upgrades (Mode B) only **enrich and add** — never rewrite or delete
a user's content — **except** the tool's own managed built-ins (`memory-lint`,
`second-opinion`, `apply-critique`, `sync-adapters`, `harvest-knowledge`, `archive-fact`, `refresh-metadata`), which are re-copied (overwritten) on upgrade. That
overwrite is scoped to tool-owned files; a user customizes a built-in only by **forking**
it under a new skill name.

**Rationale.** A repo enabled by an older version must be able to move forward safely
without losing local customization or history, and idempotent re-runs must be harmless.
The built-ins exception keeps the shared verifier/review machinery correct across every
enabled repo. **Trade-off:** the tool must carry a version ladder (`UPGRADE.md`) and
warn-before-overwrite logic for locally-modified built-ins; "additive-only" also means
superseded guidance *accumulates* rather than being deleted — which is exactly what this
ADR lifecycle and the memory decay model then manage.

## ADR-0003 — Never overwrite, never pick a winner
**Status:** Accepted · **Date:** 2026-06-13 · **Serves:** vision-agent-memory
<!-- id: adr-0003 | status: accepted | formalizes: never-pick-a-winner -->

**Abstract.** When migrating a repo that already has vendor steering, never overwrite and
never pick a winner between conflicting rules — fold each vendor's steering under a
`## Migrated rules from <vendor>` section and surface any contradiction as an Open Thread
for a human to resolve.

**Rationale.** The tool cannot safely adjudicate a team's intent; silently choosing would
destroy information and erode trust. Preserving both rules and flagging the conflict keeps
the human in control of the resolution. **Trade-off:** the merged instructions may
temporarily hold contradictory guidance until a human closes the Open Thread — the system
favors faithful preservation over immediate tidiness.

## ADR-0002 — Never delete vendor files; preserve under `legacy/`
**Status:** Accepted · **Date:** 2026-06-13 · **Serves:** vision-agent-memory
<!-- id: adr-0002 | status: accepted | formalizes: never-delete-vendor-files -->

**Abstract.** Migration never deletes a vendor's original files — it **moves** them to
`legacy/<vendor>/`, preserving their relative paths.

**Rationale.** Migration must be reversible and auditable: a user can always see, diff, and
recover exactly what they had before enablement. **Trade-off:** the repo carries a
`legacy/` tree that is otherwise dead weight — accepted as the price of a non-destructive,
trustable migration.

## ADR-0001 — Target-repo scope only
**Status:** Accepted · **Date:** 2026-06-13 · **Serves:** vision-agent-memory
<!-- id: adr-0001 | status: accepted | formalizes: target-repo-scope-only -->

**Abstract.** Every read, modify, move, and list is scoped to the resolved target-repo
root. The tool never touches anything outside it — never `~`, `~/.claude/`, Application
Support, AppData, or system paths; symlinks are resolved first and any escaping path is
reported, not followed.

**Rationale.** The user's home directory is *their* personal AI environment; the repo's
`memory/` is the *team's* shared layer. Hard isolation is the core safety guarantee that
makes the tool safe to point at any repository. **Trade-off:** the tool deliberately gives
up conveniences that would reach into personal/home config (e.g. syncing a user's global
vendor settings) — the safety boundary is worth more than the feature.
