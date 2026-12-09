- [ ] **Once its fact has faded, the ADR is the authoritative source — nothing yet prompts an agent to read
  the ledger before a Design-altitude change (proposal, open).** A contributor's report (issue #25,
  2026-12-08): a settled Key Decision is rarely referenced again, so the review archives it with its
  `(ADR-NNNN)` tag, and from then on nothing in the session-start read path points to the ledger — an agent
  can propose a change that conflicts with an accepted ADR without having read it. **The maintainer's ruling
  (2026-12-09):** a fact realized by an ADR can fade, and the ADR becomes the authoritative source; that is
  the purpose of an ADR. So the fade is intended and the report's alternative (keep tagged facts from fading,
  or leave a pointer line behind) is set aside; applied the same day by unpinning `git-hook-fragment-dispatch`
  (ADR-0007). **Open:** how the tool makes the ledger reachable when it governs. The agent recommends one rule
  in the protocol's *Work from intent* — scan the ledger (and `RFC.md`) before proposing a Design-altitude
  change; a conflict with an accepted ADR proposes a superseding one — with supersession keyed on the ADR and
  the lockstep text (`DECAY.md` §10/§12, the schema, the ledger header, `REVIEW.md`). Four questions wait on
  the maintainer: the trigger's width, naming `RFC.md`, whether an Abstract must stand on its own, and what
  the review records when it archives a fact an ADR formalizes. No tool text has changed.
  → serves: vision-agent-memory (near-zero drift: a change never conflicts silently with an accepted decision)
  → proposal: RFC-0007 in `docs/arch-decisions/RFC.md` (the reasoning lives there; this thread holds the state)
  <!-- id: ledger-authority-after-fade | created: 2026-12-09 | last_used: 2026-12-09 | uses: 1 | tier: working | origin: 2026-12-09-180839 -->
