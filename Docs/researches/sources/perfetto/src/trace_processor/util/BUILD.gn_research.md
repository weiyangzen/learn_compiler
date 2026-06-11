# Research: sources/perfetto/src/trace_processor/util/BUILD.gn

Source group: `group-007539-0e5f5706524d`
Grouped report: `Docs/researches/groups/group-007539-0e5f5706524d_research.md`

## `sources/perfetto/src/trace_processor/util/BUILD.gn`
- Purpose: large GN manifest for trace-processor utility libraries, tests, and optional feature-gated components.
- Important configuration: defines many `source_set`s (`gzip`, `descriptors`, `proto_to_args_parser`, `zip_reader`, `args_utils`, `profile_builder`, `trace_type`, etc.), with conditional blocks for zlib, SQLite, benchmarks, and standalone builds.
- Dependencies/integration: this is the wiring hub for many reusable utility layers spanning JSON, proto descriptors, blob/zip/gzip, profiling, SQL helpers, and test targets.
- Risks/study notes: comments explicitly discourage adding new trace-processor deps outside this directory for certain parsing logic; build flags materially change available targets and test coverage.
