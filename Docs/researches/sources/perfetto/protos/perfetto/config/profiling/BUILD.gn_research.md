# Research: sources/perfetto/protos/perfetto/config/profiling/BUILD.gn

Source group: `group-007472-7df230659b7c`
Grouped report: `Docs/researches/groups/group-007472-7df230659b7c_research.md`

## `sources/perfetto/protos/perfetto/config/profiling/BUILD.gn`
Purpose: build target for profiling-related proto schemas.

Important symbols/configuration:
- `deps = [ "../../common:@TYPE@" ]` shows these profiling protos depend on shared common proto definitions.
- `sources` includes `heapprofd_config.proto`, `java_hprof_config.proto`, `perf_event_config.proto`, and `smaps_config.proto`.

Dependencies/integration role:
- This target bundles several profiling configs into one generated library target.
- The common-proto dependency matches visible schema usage elsewhere in the merged file, especially `perf_event_config.proto` referencing shared perf event messages.

Risks:
- Manifest subset only includes two of the source protos; readers should not assume the full profiling package is covered here.
- Source list drift can break generated bindings or merged-schema completeness.

Study notes:
- Compared with the smaller directories, this target is notable for grouping multiple related profiling schemas under one build rule.
