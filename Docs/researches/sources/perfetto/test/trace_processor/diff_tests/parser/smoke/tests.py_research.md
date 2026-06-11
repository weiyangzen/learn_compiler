# Research: sources/perfetto/test/trace_processor/diff_tests/parser/smoke/tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/smoke/tests.py`
- Purpose: compressed-trace smoke test for baseline scheduler parsing.
- Important symbols: single `compressed.pb` query over `sched JOIN thread`.
- Dependencies/integration: verifies decompression plus core sched/thread ingestion.
- Risks/study notes: narrow but foundational; failures likely indicate catastrophic parser or decompressor regressions.
