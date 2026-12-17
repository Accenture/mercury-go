# Architecture Decision Records (ADR)

> **For humans.** This is the project's governance-facing log of significant, durable
> **architecture decisions** — one decision per entry, with its rationale and the
> trade-offs it accepts. It is read **on demand**, not part of the per-session agent
> read path, so it adds **zero default token cost**; an agent scans it before proposing an
> architectural change. **Proposals are not ADRs:** work under
> consideration lives in the sibling register `RFC.md` (`RFC-NNNN`, its own sequence) and
> reaches this ledger only on acceptance. **Only decisions in force are listed here:** an
> entry that is superseded or deprecated moves to the sibling `ARCHIVE.md`, which keeps the
> history.

## What an ADR is (and is not)

An ADR records *why* a load-bearing architectural choice was made — the kind of decision
that is expensive to reverse and that a newcomer or auditor needs the reasoning behind. It
is the **Design** altitude of the VBDI loop made durable: Current State → Vision → Blueprint
→ **Design** → Implementation → Feedback.

**Map, don't duplicate.** While its fact is live, the constraint text stays in
`memory/continuity.md` (`## Architectural Invariants` / `## Key Decisions`) — the *what* that
holds *now*, carries an `id`, and is read every session — and the ADR is the durable *why*:
context, alternatives, and consequences. They cross-link: `formalizes:` here points to the
continuity `id`, and each invariant/decision carries a visible `(ADR-NNNN)` tag in its title
(a pointer for humans — on its own **not** a cue for the agent to open this file). The two
never compete: a change to the decision supersedes both.

**After the fact fades, this ledger is the authoritative source.** An invariant never decays,
but a Key Decision that an ADR formalizes fades and is archived like any other fact, carrying
its `(ADR-NNNN)` number into the archive; from then on the accepted ADR states the decision —
that is the purpose of an ADR. So an entry's **Abstract stands on its own** (it gives the
overall context: what was decided and its scope, complete without the fact), and an agent
scans this ledger — headings and status first, then the entries in the area, plus `RFC.md` for
open proposals — **before proposing an architectural change**: a new or changed Key Decision
or Architectural Invariant, the design of a feature that may change the architecture, or
anything else that would warrant an ADR. Routine work such as a bug fix is not a trigger. A
change that conflicts with an accepted ADR proposes a superseding one.

## Lifecycle (mirrors `DECAY.md` §9)

- **Status:** `Accepted` → `Superseded` / `Deprecated`. An entry is written only when a
  decision is accepted; work under consideration lives in `RFC.md`, never here as `Proposed`
  — a withdrawn proposal has no honest ledger status.
- **In force here, history in `ARCHIVE.md` — never deleted.** A decision that no longer holds
  is **superseded** (replaced by a newer ADR) or **deprecated** (expired or invalidated: no
  longer relevant, not replaced). Its `Status` is updated and the entry moves, whole, to the
  sibling `ARCHIVE.md` in the same change. So this ledger lists only the decisions in force,
  and stays short enough to scan however often decisions are replaced; the archive keeps the
  history.
- To supersede: add a new ADR with `Supersedes: ADR-NNNN`, set the old one to
  `Status: Superseded by ADR-NNNN`, and move the old one to `ARCHIVE.md`.
- Numbering is monotonic and a number is never reused — a gap here is an entry in
  `ARCHIVE.md`; entries are listed **newest first**.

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

---

*(No entries yet. The first accepted decision goes here, newest first — promoted from its
`RFC.md` proposal at the maintainer's gate.)*
