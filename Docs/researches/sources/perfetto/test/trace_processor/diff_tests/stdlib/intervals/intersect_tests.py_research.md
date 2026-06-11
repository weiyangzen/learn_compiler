# Research: sources/perfetto/test/trace_processor/diff_tests/stdlib/intervals/intersect_tests.py

Source group: `group-007568-cf3506f4c982`
Grouped report: `Docs/researches/groups/group-007568-cf3506f4c982_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/stdlib/intervals/intersect_tests.py`
- Purpose/integration: broad coverage for `intervals.intersect`, including `_interval_intersect!`, `_interval_intersect_single!`, and `_interval_intersect_with_col_names!`; also checks equivalence against `SPAN_JOIN` and interoperability with `counters.intervals`.
- Risks/study notes: this is one of the most contract-heavy files in the set: it fixes half-open interval behavior, explicit instant (`dur=0`) handling, unsorted input tolerance, partition semantics, custom column-name support, and large-scale correctness/performance expectations via span-join comparisons.
