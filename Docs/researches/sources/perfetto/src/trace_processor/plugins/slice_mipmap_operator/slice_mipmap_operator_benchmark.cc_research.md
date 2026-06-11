# Research: sources/perfetto/src/trace_processor/plugins/slice_mipmap_operator/slice_mipmap_operator_benchmark.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/slice_mipmap_operator/slice_mipmap_operator_benchmark.cc`
Benchmark harness for `SliceMipmapOperator::FilterImpl`. It loads `test/data/slice_mipmap_benchmark.csv` into in-memory operator state, runs several real-UI-derived window queries across zoom levels, and reports counters for number of windows and result rows. Dependencies include benchmark framework, file/string helpers, and the operator header. Integration role: measures pure query-path performance independent of SQLite/module setup. Risks/study notes: it does not validate correctness beyond successful execution, and input ids are synthetic per-depth indices rather than original slice ids.
