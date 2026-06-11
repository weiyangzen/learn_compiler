# Research: sources/perfetto/include/perfetto/ext/tracing/core/shared_memory.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/tracing/core/shared_memory.h`
Abstract transport-owned shared memory object plus factory. The notable design detail is “deep const” for `start()`, tying buffer mutability to object constness. Integration role is the low-level buffer primitive used by tracing service and producers; risk is that platform-specific lifetime/handle details are intentionally external.
