# Research: sources/perfetto/src/trace_processor/BUILD.gn

Source group: `group-007497-454a74bb0e92`
Grouped report: `Docs/researches/groups/group-007497-454a74bb0e92_research.md`

## `sources/perfetto/src/trace_processor/BUILD.gn`
- Central GN build graph for trace processor libraries, tools, tests, wasm artifacts, fuzzers, and benchmarks.
- Important configuration: guarded by `assert(enable_perfetto_trace_processor)`, splits `storage_minimal`, `lib`, shell libraries, wasm libs, unittest groupings, and optional feature deps via build flags.
- Dependencies: extensive cross-tree deps on proto targets, importers, plugins, sqlite, metrics, symbolization, and generated descriptors.
- Integration role: top-level composition point for trace processor build variants.
- Risks/study notes: feature flags materially reshape the dependency graph and artifact set; comments show deliberate binary-size separation between minimal and full shells.
