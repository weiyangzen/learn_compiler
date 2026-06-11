# Research: sources/perfetto/src/trace_processor/importers/pprof/BUILD.gn

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/pprof/BUILD.gn`
- Purpose: GN target for pprof importer.
- Key target: single `pprof` source set with `pprof_trace_reader.{cc,h}`.
- Dependencies: pprof zero-copy proto definitions, protozero, common importer/mapping/stack/profile infrastructure, tables/types/storage, and build-id utility.
- Study notes: build is intentionally narrow; pprof import path is standalone compared with broader proto/perf importers.
