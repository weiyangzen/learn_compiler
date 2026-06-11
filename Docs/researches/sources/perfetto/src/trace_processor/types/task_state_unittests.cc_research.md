# Research: sources/perfetto/src/trace_processor/types/task_state_unittests.cc

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/types/task_state_unittests.cc`
- Purpose: unit tests for version-dependent `TaskState` decoding and systrace round-tripping.
- Important symbols: tests for default 4.4 behavior, 4.8, 4.14, preemption-bit migration, `FromParsedFlags`, and systrace conversions.
- Dependencies/integration: depends only on `task_state.h` and gtest; serves as executable spec for version thresholds and output strings.
- Risks/study notes: tests cover happy-path mappings well but do not probe invalid inputs or future kernel deviations.
