# Research: sources/perfetto/src/trace_processor/metrics/BUILD.gn

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/metrics/BUILD.gn`
Purpose: GN build definition for C++ metric infrastructure and its tests.

Important symbols/configuration: `perfetto_cc_proto_descriptor` targets for metrics descriptors; `source_set("metrics")`; public dependency on generated amalgamated SQL metrics header and descriptor utilities; guarded by `assert(enable_perfetto_trace_processor_sqlite)`.

Dependencies/integration: binds C++ metrics engine to proto descriptors, SQLite, Perfetto SQL engine, and generated SQL metric bundles.

Risks: build shape assumes SQLite-enabled trace processor; descriptor generation is a hard dependency for metric proto construction.

Study notes: this is the bridge from raw SQL metric sources to compiled trace processor metric support.
