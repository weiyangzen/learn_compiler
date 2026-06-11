# Research: sources/perfetto/src/trace_redaction/collect_system_info_unittest.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/collect_system_info_unittest.cc`
- Purpose: tests CPU-count inference from ftrace bundles and synthetic-thread allocation behavior.
- Important symbols: `AppendFtraceEvent`, `AppendSchedSwitch`, `SystemInfoTest`, `BuildSyntheticProcessTest`.
- Dependencies: generated ftrace/trace protos, status macros/matchers.
- Integration role: confirms that reserving CPU `N` implies `N+1` logical CPUs and therefore `N+1` synthetic tids.
- Risks/study notes: tests only the CPU path, not any other future `system_info` inputs.
