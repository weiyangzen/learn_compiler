# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/gpu/context.sql

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/std/gpu/context.sql`
- Purpose: expose `gpu_context`, mapping graphics `context_id` to `pid` and API. Integration: typed wrapper over `__intrinsic_gpu_context`, useful for joining GPU render-stage events back to process/API origin. Risk: scope is limited to contexts interned from GPU render-stage packets.
