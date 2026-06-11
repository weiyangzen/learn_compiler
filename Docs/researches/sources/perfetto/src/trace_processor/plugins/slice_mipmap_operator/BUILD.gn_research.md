# Research: sources/perfetto/src/trace_processor/plugins/slice_mipmap_operator/BUILD.gn

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/slice_mipmap_operator/BUILD.gn`
Build file for the slice mipmap virtual table module plus optional benchmark target gated by `enable_perfetto_benchmarks`. Core target links containers, plugin infra, SQLite, SQL engine, and galloping search utility. Integration role: packages a zoomed-out slice aggregation operator and its performance harness. Study note: benchmark target depends on CSV test data and benchmark framework but not gtest.
