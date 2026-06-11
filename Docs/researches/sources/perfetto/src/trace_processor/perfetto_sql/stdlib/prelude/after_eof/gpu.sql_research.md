# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/gpu.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/prelude/after_eof/gpu.sql`
- Purpose: typed `gpu` view over `__intrinsic_gpu`. Important columns: `ugpu`, vendor/model/architecture/uuid/PCI BDF, `machine_id`, `arg_set_id`. Integration: canonical GPU identity table for joins from GPU counters/events. Risk: only rows with non-null `gpu` are exposed; remote-machine semantics require preferring `ugpu`.
