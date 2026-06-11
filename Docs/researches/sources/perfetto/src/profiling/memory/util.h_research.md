# Research: sources/perfetto/src/profiling/memory/util.h

Source group: `group-007490-2d67b135d585`
Grouped report: `Docs/researches/groups/group-007490-2d67b135d585_research.md`

## `sources/perfetto/src/profiling/memory/util.h`
- Purpose: defines `PERFETTO_CROSS_ABI_ALIGNED`, a macro for making struct layout consistent between 32-bit and 64-bit builds.
- Important symbols/config: `#define PERFETTO_CROSS_ABI_ALIGNED(type) alignas(sizeof(type)) type`.
- Dependencies/integration: used by shared-memory metadata and wire-protocol structs where exact field alignment/size matters across ABIs.
- Risks/study notes: this is a low-level ABI helper; downstream static asserts are the real enforcement points.
