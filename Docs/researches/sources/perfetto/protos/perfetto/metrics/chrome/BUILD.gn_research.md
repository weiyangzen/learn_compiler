# Research: sources/perfetto/protos/perfetto/metrics/chrome/BUILD.gn

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/chrome/BUILD.gn`
Purpose: GN build entry for Chrome metrics protos and their descriptor bundle. Key symbols/config: `perfetto_proto_library("@TYPE@")`, `proto_generators = [ "zero" ]`, imports from `perfetto_protobuf_src_dir`, deps on parent metrics/custom options, descriptor output `all_chrome_metrics.descriptor`, and `descriptor_root_source = "all_chrome_metrics.proto"`. Dependencies/integration: feeds a specific trace-processor generator target via `generator_visibility`. Risks/study notes: manifest-driven source list means adding/removing Chrome metrics requires updating both `all_chrome_metrics.proto` and this build file.
