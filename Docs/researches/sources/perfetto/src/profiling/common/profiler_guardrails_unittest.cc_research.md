# Research: sources/perfetto/src/profiling/common/profiler_guardrails_unittest.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/profiling/common/profiler_guardrails_unittest.cc`
- Purpose: verifies CPU and memory threshold calculations using synthetic `/proc` content.
- Important symbols/tests: uses temp files with realistic `/proc/self/stat` and `/proc/self/status` payloads to check exceeded/non-exceeded cases.
- Dependencies/integration: tests the parsing and threshold logic without needing actual process load.
- Risks/study notes: CPU tests depend on host `sysconf(_SC_CLK_TCK)` conversion, matching production logic.
