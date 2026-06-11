# Research: sources/perfetto/include/perfetto/public/pb_packed.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/pb_packed.h`
- Purpose: typed helpers for zero-copy serialization of packed repeated protobuf fields using nested-message mechanics.
- Key symbols: `PerfettoPbPackedMsg*` structs for integer, zigzag, fixed, float, and double variants; corresponding `Append` functions.
- Dependencies/integration: used through `PERFETTO_PB_FIELD(..., PACKED, ...)` begin/end accessors in generated/public message definitions.
- Risks/study notes: packed encoding still pays the generic 4-byte reserved-length overhead; appenders rely on caller choosing the correct packed helper type matching schema encoding.
