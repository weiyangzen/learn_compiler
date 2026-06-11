# Research: sources/perfetto/src/shared_lib/track_event/category_impl.cc

Source group: `group-007496-f16eb8dd96e7`
Grouped report: `Docs/researches/groups/group-007496-f16eb8dd96e7_research.md`

## `sources/perfetto/src/shared_lib/track_event/category_impl.cc`
Purpose: per-category instance bitmap/flag state transitions for enable/disable events. Key logic is `EnableInstance` and `DisableInstance`, using atomic bit operations and optional callbacks; integration role is the fast-path gating state read by tracing macros/LL emitters; risks/study notes: memory ordering is deliberately paired with datasource trace loads, and the bitmap is only `uint8_t`, so supported instance count is tightly coupled to Perfetto’s internal max.
