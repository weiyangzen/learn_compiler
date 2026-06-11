# Research: sources/perfetto/test/stress_test/configs/heavy.cfg

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/stress_test/configs/heavy.cfg`
- Purpose: large-scale concurrency case with deep nesting and explicit producer shared-memory tuning.
- Important configuration: `32` processes, `10` threads each, `nesting: 10`, burst mode enabled, trace buffer `320000 KB`, producer shm `4000 KB`, page size `4 KB`.
- Dependencies/integration: uniquely exercises `trace_config.producers` settings alongside stress producer behavior.
- Risks/study notes: very large thread/process counts make this the strongest scheduler/resource stressor in the visible preset set.
