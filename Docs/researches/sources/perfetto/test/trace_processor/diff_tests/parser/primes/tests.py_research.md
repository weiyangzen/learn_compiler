# Research: sources/perfetto/test/trace_processor/diff_tests/parser/primes/tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/primes/tests.py`
- Purpose: smoke tests for `.primestrace` parsing into generic `slice` and `track` tables.
- Important symbols: `PrimesTraceParser(TestSuite)` with one slice query and one track query over `primes_trace_for_test.primestrace`.
- Dependencies/integration: validates parser output via ordinary trace processor schema rather than parser-private tables.
- Risks/study notes: low semantic coverage; mostly confirms the parser emits stable IDs/names and non-null track names for a sample trace.
