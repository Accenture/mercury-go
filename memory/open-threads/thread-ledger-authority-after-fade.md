- [x] **Once its fact has faded, the ADR is the authoritative source — the ledger is scanned before an
  architectural change (v4.42.5).** Shipped in v4.42.5 on the maintainer's go for RFC-0007 option (a), promoted
  to ADR-0010; raised by a contributor's report (issue #25). The protocol's *Work from intent* has the agent scan
  the ledger and the register's open proposals before proposing an architectural change; `archive-fact` keeps a
  faded fact's `(ADR-NNNN)` number in its index line; `DECAY.md` §10/§12, `REVIEW.md` steps 4 and 10, the schema
  and the ledger headers follow. Lesson: a pointer that lives on a decaying fact decays with it — a rule that
  must outlive the fact belongs in the protocol, the one tool-owned file in every session's read path. Live
  record: Key Decision `adr-authoritative-after-fade`.
  → proposal: RFC-0007 in `docs/arch-decisions/RFC.md` (Promoted → ADR-0010)
  → serves: vision-agent-memory (near-zero drift: a change never conflicts silently with an accepted decision)
  raised in 2026-12-09-180839; closed in 2026-12-09-182445
  <!-- id: ledger-authority-after-fade | created: 2026-12-09 | last_used: 2026-12-09 | uses: 2 | tier: archive-candidate | origin: 2026-12-09-180839 -->
