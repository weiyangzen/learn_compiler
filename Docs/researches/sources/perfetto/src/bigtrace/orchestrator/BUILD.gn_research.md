# Research: sources/perfetto/src/bigtrace/orchestrator/BUILD.gn

Source group: `group-007486-72d7645605fb`
Grouped report: `Docs/researches/groups/group-007486-72d7645605fb_research.md`

## `sources/perfetto/src/bigtrace/orchestrator/BUILD.gn`
- Purpose: GN target definition for the Bigtrace orchestrator executable.
- Important symbols/config: build is gated by `enable_perfetto_trace_processor`, `enable_perfetto_trace_processor_sqlite`, and `enable_perfetto_grpc`; target `orchestrator_main` includes orchestrator core plus task/address pool helpers.
- Dependencies/integration: links gRPC, Bigtrace proto/grpc targets, `src/base`, and `src/base/threading`.
- Risks/study notes: no tests defined here; feature availability is entirely compile-time gated.
