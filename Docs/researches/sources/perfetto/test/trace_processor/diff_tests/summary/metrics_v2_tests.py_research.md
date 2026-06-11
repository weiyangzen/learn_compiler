# Research: sources/perfetto/test/trace_processor/diff_tests/summary/metrics_v2_tests.py

Source group: `group-007569-3c5f1c95de49`
Grouped report: `Docs/researches/groups/group-007569-3c5f1c95de49_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/summary/metrics_v2_tests.py`
Purpose: exercises the Metric V2 structured specification path rather than plain SQL tests. Important symbols are `MetricV2SpecTextproto`, query forms (`table`, `simple_slices`, `sql`, `inner_query`, `group_by`), aggregate ops like `DURATION_WEIGHTED_MEAN`, `MAX`, `SUM`, `COUNT`, and `PERCENTILE`, and spec echoing in expected proto-like CSV output. Dependencies are real traces, the local synthetic slice generator, stdlib modules referenced from specs, and the metrics engine that materializes “bundle” rows. Integration role is to validate parsing, grouping, column aliasing, SQL preambles, multi-statement SQL, inferred columns, and percentile support in the summary pipeline. Risks/study notes: several tests verify not only values but round-tripped spec metadata, making this suite sensitive to serialization changes as well as computation changes.
