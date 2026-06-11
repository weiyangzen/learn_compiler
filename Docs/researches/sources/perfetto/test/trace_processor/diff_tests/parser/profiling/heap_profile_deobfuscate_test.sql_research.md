# Research: sources/perfetto/test/trace_processor/diff_tests/parser/profiling/heap_profile_deobfuscate_test.sql

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/profiling/heap_profile_deobfuscate_test.sql`
- Purpose: reusable SQL assertion for heap-profile deobfuscation tests.
- Important symbols: `SELECT deobfuscated_name, mapping, rel_pc FROM stack_profile_frame ORDER BY name`.
- Dependencies/integration: consumed by `tests_heap_profiling.py` against multiple trace variants.
- Risks/study notes: intentionally narrow; only checks frame-level deobfuscation output, not allocations or callsites.
