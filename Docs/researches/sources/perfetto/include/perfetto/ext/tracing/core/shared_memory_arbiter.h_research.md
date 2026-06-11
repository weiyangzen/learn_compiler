# Research: sources/perfetto/include/perfetto/ext/tracing/core/shared_memory_arbiter.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/core/shared_memory_arbiter.h`
Producer-side manager that vends `TraceWriter`s and coordinates shared-memory commits. Key responsibilities include bound vs unbound/startup modes, reservation-based buffer binding, flush notifications, commit batching, direct SMB patching, emulated SMB scraping, and shutdown sequencing. Risks are strong threading/state constraints, especially around unbound startup tracing where only `BufferExhaustedPolicy::kDrop` is supported.
