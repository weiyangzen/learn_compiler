# Research: sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf/stacks_test.sql

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/simpleperf/stacks_test.sql`
- Purpose: reconstructs distinct resolved stack strings from perf callsites.
- Important symbols: windowed `string_agg` over `stack_profile_symbol`, recursive `child` CTE walking `stack_profile_callsite.parent_id`, final `DISTINCT name`.
- Dependencies/integration: reused by both simpleperf and zip tests.
- Risks/study notes: only includes a whitelist of symbols `main,A,B,C,D,E`; designed for compact fixture validation, not generic stack reconstruction.
