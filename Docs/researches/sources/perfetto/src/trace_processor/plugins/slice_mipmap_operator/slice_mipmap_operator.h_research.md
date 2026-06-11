# Research: sources/perfetto/src/trace_processor/plugins/slice_mipmap_operator/slice_mipmap_operator.h

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/slice_mipmap_operator/slice_mipmap_operator.h`
Declares the full virtual table module, its state types (`Slice`, `Agg`, `PerDepth`, `State`, `Result`, `Cursor`), and `FilterImpl` for benchmarking reuse. Integration role: API and state contract for the mipmap operator plus module lifecycle hooks. Study note: comments clarify “mipmap” is really max-duration aggregation over windows; `kCreateOnly` means the module materializes state at table creation time from a source query.
