# Research: sources/perfetto/protos/perfetto/metrics/webview/BUILD.gn

Source group: `group-007474-cf9faaed58d7`
Grouped report: `Docs/researches/groups/group-007474-cf9faaed58d7_research.md`

## `sources/perfetto/protos/perfetto/metrics/webview/BUILD.gn`
Purpose: GN build file for WebView metric descriptors/extensions. Key symbols/config: `perfetto_proto_library("@TYPE@")`, `sources` for `all_webview_metrics.proto` and `webview_jank_approximation.proto`, dependency on parent metrics target, descriptor output `all_webview_metrics.descriptor`, and empty `proto_generators = []`. Dependencies/integration: descriptor generation is exposed to a trace-processor generator target via `generator_visibility`. Risks/study notes: unlike Chrome/common builds, it does not request code generators here, which suggests descriptor-centric usage.
