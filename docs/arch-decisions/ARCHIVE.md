# Architecture Decision Records — Archive

> **For humans.** The history of the ledger: every ADR whose decision is **no longer in
> force**. The ledger, `ADR.md`, holds only the decisions in force; an entry that is
> superseded or deprecated moves here, so the ledger stays short enough to scan however
> often decisions are replaced. Read **on demand** — never part of the per-session agent
> read path, and not part of the scan an agent makes before proposing an architectural
> change (that scan reads the ledger and the open proposals in `RFC.md`). Introduced in
> v4.43.0 (ADR-0011).

## Rules

- **Moved, never deleted.** An entry leaves the ledger only by moving here, in the same
  change that sets its `Status` — `Superseded by ADR-NNNN` (replaced by a newer ADR) or
  `Deprecated` (expired or invalidated: no longer relevant, not replaced).
- **Whole.** The entry keeps its number, title, date, Abstract and Rationale as accepted —
  the reasoning is the history. Only its `Status` line and its entry comment change; its
  Rationale may gain a closing sentence saying when and why the decision stopped holding.
- **Links that now cross the two files are repaired**, in either direction: a same-file
  link such as `#adr-NNNN` becomes `ADR.md#adr-NNNN` in an entry moved here, and
  `ARCHIVE.md#adr-NNNN` where the ledger points at a moved entry.
- **A number is never reused.** A gap in the ledger's numbering is an entry in this file.
- **Newest first**, by number, in the ledger's entry format.
- **When to read it.** To follow a `Supersedes:` link from the ledger, to learn why an
  earlier decision was dropped before proposing something like it again, or for an audit.

> **Seed note.** ADR-0004 was moved here from `ADR.md` on **2026-12-17**, when this archive
> was introduced. It was superseded by ADR-0006 on 2026-06-16 and had stayed in the ledger,
> marked `Superseded`, under the earlier rule that an entry is left in place.

---

## ADR-0004 — No-code, markdown-only (the files are the product)
**Status:** Superseded by ADR-0006 · **Date:** 2026-06-13 · **Serves:** vision-agent-memory
<!-- id: adr-0004 | status: superseded | formalizes: no-code-markdown-only | superseded-by: ADR-0006 -->

**Abstract.** The system is **no-code and markdown-only**: the markdown files *are* the
product and an AI agent is the runtime — no build, lint, or test step, nothing executes.

**Rationale.** Portability and vendor-neutrality with zero setup, and a system a human can
audit by reading it; a CLI / daemon / index-server alternative was rejected as install +
maintenance burden and vendor coupling. **Superseded by ADR-0006 (2026-06-16):** the v4.1.x
skills layer introduced optional bundled helper `scripts/` (e.g. `memory-lint`), so the
absolute *"markdown-only"* no longer strictly held. ADR-0006 preserves the intent in refined
form — *the tool itself runs no code*; a skill may carry optional scripts the agent/vendor
runs at the user's direction. **Consequence:** the line moved from "no script may exist" to
"the tool executes nothing," keeping the no-install / auditable guarantees while allowing
optional, agent-invoked helpers.
