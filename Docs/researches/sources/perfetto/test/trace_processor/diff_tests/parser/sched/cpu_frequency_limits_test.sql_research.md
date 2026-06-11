# Research: sources/perfetto/test/trace_processor/diff_tests/parser/sched/cpu_frequency_limits_test.sql

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/sched/cpu_frequency_limits_test.sql`
- Purpose: reusable SQL to extract CPU min/max frequency limit counters.
- Important symbols: filters `counter_track.name GLOB "* Freq Limit"` and normalizes labels with `REPLACE(name, " Freq Limit", "")`.
- Dependencies/integration: used by sched parser tests for both textproto and systrace inputs.
- Risks/study notes: depends on exact counter naming convention; if names change, both parser and test query break.
