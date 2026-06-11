# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/intervals/tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/intervals/tests.py`
- Purpose/integration: mixed coverage for `intervals.overlap` and some intersect helpers: overlap counting, grouped overlap counting, overlap detection, root/child flattening, self-intersection grouping, and overlapping-interval merge routines including partitioned variants.
- Risks/study notes: adjacency and zero-duration handling are explicit here and easy to regress; the merge tests also document that partition keys can be strings, numbers, multiple columns, or NULL-containing tuples.
