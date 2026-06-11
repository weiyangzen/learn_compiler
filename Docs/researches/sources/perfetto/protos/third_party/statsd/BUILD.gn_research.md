# Research: sources/perfetto/protos/third_party/statsd/BUILD.gn

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/protos/third_party/statsd/BUILD.gn`
Purpose: GN target for vendored statsd shell protos.

Important symbols/configuration: `perfetto_proto_library("config_@TYPE@")` generates only `"zero"` output for `shell_config.proto` and `shell_data.proto`.

Dependencies/integration: zero-copy/minimal generated code is enough here because these appear to be lightweight config/data payloads used by Perfetto statsd import paths.

Risks/study notes: target naming is prefixed `config_`, so downstream references need the right generated target name rather than the directory name.
