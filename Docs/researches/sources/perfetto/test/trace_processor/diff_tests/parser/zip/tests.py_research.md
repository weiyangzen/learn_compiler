# Research: sources/perfetto/test/trace_processor/diff_tests/parser/zip/tests.py

Source group: `group-007566-8d2a3bddde76`
Grouped report: `Docs/researches/groups/group-007566-8d2a3bddde76_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/parser/zip/tests.py`
- Purpose: archive-container parsing tests for zip/tar.gz tokenization, multi-file ordering, combined logcat/proto traces, and multi-trace clock handling.
- Important symbols: `__intrinsic_trace_file`, reuse of `../simpleperf/stacks_test.sql`, and logcat timestamp bounding via min/max slice timestamps.
- Dependencies/integration: exercises container parsing plus downstream parsers selected by embedded file type (`proto`, `perf`, `symbols`).
- Risks/study notes: `processing_order` assertions are important ABI-like behavior for multi-file archives because they control symbol/trace pairing.
