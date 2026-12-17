# Architecture Decision Records — Archive

> **For humans.** The history of the ledger: every ADR whose decision is **no longer in
> force**. The ledger, `ADR.md`, holds only the decisions in force; an entry that is
> superseded or deprecated moves here, so the ledger stays short enough to scan however
> often decisions are replaced. Read **on demand** — never part of the per-session agent
> read path, and not part of the scan an agent makes before proposing an architectural
> change (that scan reads the ledger and the open proposals in `RFC.md`).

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

---

*(No entries yet. The first superseded or deprecated ADR moves here from `ADR.md`, newest
first.)*
