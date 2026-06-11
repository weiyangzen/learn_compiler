# Research: sources/perfetto/python/perfetto/common/query_result_iterator.py

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/common/query_result_iterator.py`
- Reconstructs row-oriented Python access over trace-processor `QueryResult` protobuf batches, including optional conversion to pandas or polars.
- Important implementation points: `_extract_strings` decodes `string_cells` with UTF-8 `ignore`; constants mirror `QueryResult.CellsBatch.CellType` enum values; `Row` stores dynamic attributes per column; constructor validates final batch marker and cell divisibility.
- Dependencies: `PerfettoException`, optional `numpy`, `pandas`, and `polars`; it consumes batches shaped like `trace_processor.proto` parallel arrays (`cells`, `varint_cells`, `float64_cells`, `string_cells`, `blob_cells`).
- Risks/study notes: `__iter__` returns `self`, so iteration is stateful and single-pass unless a new iterator is built; numpy fast-path assumes per-type payload counts align exactly with cell-type occurrences; non-UTF8 strings are silently lossy-decoded.
