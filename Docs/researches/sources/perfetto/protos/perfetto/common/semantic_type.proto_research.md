# Research: sources/perfetto/protos/perfetto/common/semantic_type.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/semantic_type.proto`
- Purpose: annotate string fields with semantic filter categories.
- Important symbols: `SemanticType` enum with `ATRACE`, `JOB`, `WAKELOCK`.
- Integration role: feeds the proto field filtering system described in the linked RFC.
- Risks: small enum today, but downstream filters must handle unknown/new values safely.
- Study notes: comments frame this as a filtering hint, not a display label.
