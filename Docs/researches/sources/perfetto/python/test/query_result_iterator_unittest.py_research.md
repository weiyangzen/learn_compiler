# Research: sources/perfetto/python/test/query_result_iterator_unittest.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/test/query_result_iterator_unittest.py`
Purpose: unit tests for `QueryResultIterator` row iteration plus pandas/polars conversions.

Important symbols/configuration: constructs synthetic `CellsBatch` protos from `ProtoFactory`, aliases cell enum values, and validates single-batch, multi-batch, null handling, malformed batches, invalid cell types, and missing-polars behavior.

Dependencies/integration: depends on `perfetto.common.query_result_iterator`, dynamic protos, and optional `polars`.

Risks/study notes: one pandas test (`test_empty_batch_as_pandas`) references undefined `str_values`/`int_values`, which is a local test bug visible in the snippet. The suite exercises data-integrity assumptions encoded in the iterator.
