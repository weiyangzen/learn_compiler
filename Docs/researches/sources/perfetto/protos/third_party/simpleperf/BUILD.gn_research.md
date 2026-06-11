# Research: sources/perfetto/protos/third_party/simpleperf/BUILD.gn

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/protos/third_party/simpleperf/BUILD.gn`
Purpose: GN build file for vendored simpleperf protos.

Important symbols/configuration: `perfetto_proto_library("@TYPE@")` generates both `"zero"` and `"cpp"` outputs for `cmd_report_sample.proto` and `record_file.proto`. It also emits a merged descriptor file named `simpleperf.descriptor` rooted at `cmd_report_sample.proto`.

Dependencies/integration: the descriptor artifact is important to Python-side trace/test tooling, especially code that dynamically instantiates simpleperf protos.

Risks/study notes: `descriptor_root_source` means import reachability matters; if new simpleperf protos are added but not reachable from `cmd_report_sample.proto`, they may not end up in the descriptor set consumers expect.
