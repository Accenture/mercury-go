- [x] **(blueprint)** Multi-user concurrent contribution — **closed 2026-12-17 as delivered** (maintainer; stalled 41
  sessions). The structural work shipped in v4.39.0, the merge-scale layout: one thread per file, archive
  union-merge, serialized reviews, the derived `last_session` field removed (`docs/DESIGN-merge-scale.md`). The one
  item left open, live validation with simultaneous contributors, is met in practice — multiple field
  installations already work this way. Lesson: an item that only field use can deliver is closed by the owner's
  word that it is in use; no session here could produce that event, so the thread sat idle while its subject was
  live. → serves: vision-agent-memory
  raised in 2026-06-15-000531; closed in 2026-12-17-181214
  <!-- id: bp-multi-user | created: 2026-06-15 | last_used: 2026-12-17 | uses: 10 | tier: active | origin: 2026-06-15-000531 -->
