# Research: sources/perfetto/src/traceconv/pprof_builder.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/pprof_builder.cc`
- Purpose: converts trace-processor profiling tables into serialized pprof `Profile` protos for native heap, Java heap graph, and perf sampling paths; `TraceToPprof` is the public entry and dispatches by `ConversionMode`.
- Key symbols: `LocationTracker` interns `Function`/`Location`; `PreprocessLocations` and `PreprocessLocationsForJavaHeap` build root-first callstacks from SQL; `GProfileBuilder` writes sample types, samples, locations, functions, mappings, and string table. Dependencies are heavily SQL/table-shape driven (`stack_profile_*`, `heap_profile_allocation`, `experimental_flamegraph`, `perf_sample`) plus `profile.pbzero`.
- Integration/risk/study notes: profile correctness depends on stable SQL schemas and assumptions like leaf-first `sample.location_id`, aligned heap view iterators, and complete mapping/symbol rows; many failures log DFATAL/ELOG and return empty output rather than recovering.
