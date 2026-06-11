# Research: sources/perfetto/protos/perfetto/metrics/common/BUILD.gn

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/common/BUILD.gn`
Purpose: GN build file for common metric protos in this subset. Key symbols/config: `perfetto_proto_library("@TYPE@")`, `proto_generators = [ "zero" ]`, and `sources = [ "clone_duration.proto" ]`. Dependencies/integration: minimal build target for shared/common metrics. Risks/study notes: currently tiny; any future common proto additions must be kept aligned with this explicit source list.
