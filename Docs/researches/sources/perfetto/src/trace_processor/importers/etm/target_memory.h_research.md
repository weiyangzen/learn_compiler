# Research: sources/perfetto/src/trace_processor/importers/etm/target_memory.h

Source group: `group-007505-69fa6f7d5dda`
Grouped report: `Docs/researches/groups/group-007505-69fa6f7d5dda_research.md`

## `sources/perfetto/src/trace_processor/importers/etm/target_memory.h`
Purpose: query interface for “which mapping covered this thread/address/range at time T?”. Key methods are `FindMapping`, `IsKernelAddress`, and static storage bootstrap/accessors.
Integration: consumed by `TargetMemoryReader` and ultimately OpenCSD memory callbacks. Study note: kernel space is treated as globally shared; user lookups are thread-scoped via `tid`.
