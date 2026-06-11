# Research: sources/perfetto/protos/third_party/primes/BUILD.gn

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/protos/third_party/primes/BUILD.gn`
Purpose: GN wrapper to compile the vendored Primes tracing proto.

Important symbols/configuration: imports `proto_library.gni`, defines `perfetto_proto_library("@TYPE@")` with source `primes_tracing.proto`, `import_dirs = [ "${perfetto_protobuf_src_dir}" ]`, and no explicit deps.

Dependencies/integration: build-time only; `@TYPE@` implies template-driven target naming from Perfetto’s proto build system. `import_dirs` exposes the shared protobuf include root.

Risks/study notes: minimal target, so any future cross-proto imports must be added explicitly. The unusual copyright year `2026` suggests this is newly added or mirrored content.
