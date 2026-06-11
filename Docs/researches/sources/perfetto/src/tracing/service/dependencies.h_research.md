# Research: sources/perfetto/src/tracing/service/dependencies.h

Source group: `group-007555-7650cd3de5bc`
Grouped report: `Docs/researches/groups/group-007555-7650cd3de5bc_research.md`

## `sources/perfetto/src/tracing/service/dependencies.h`
- Purpose: injectable dependency bundle for `TracingServiceImpl`.
- Important symbols: `Dependencies` struct with `unique_ptr<Clock>` and `unique_ptr<Random>`.
- Dependencies/integration: directly couples the new clock/random abstractions to service construction or testing.
- Risks/study notes: visible scope is intentionally narrow; any additional injectable dependencies would likely land here.
