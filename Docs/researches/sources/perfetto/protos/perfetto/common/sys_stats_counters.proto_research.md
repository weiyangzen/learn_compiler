# Research: sources/perfetto/protos/perfetto/common/sys_stats_counters.proto

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/common/sys_stats_counters.proto`
- Purpose: canonical enums for Linux `/proc/meminfo` and `/proc/vmstat` counters.
- Important symbols: `MeminfoCounters`, `VmstatCounters` with extensive numeric catalogues.
- Integration role: shared mapping between parsed kernel stats and trace representation; comment calls out corresponding `sys_stats_counters.h`.
- Risks: enum numbering is effectively ABI for parser/output consumers; additions must stay synchronized with code that turns these enums into strings.
- Study notes: this file is mostly data, but it encodes a large compatibility surface.
