# Research: sources/perfetto/protos/perfetto/config/qnx/BUILD.gn

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/qnx/BUILD.gn`
Build target for `qnx_config.proto`, with a dependency on `../../common:@TYPE@`. That dependency suggests generated code needs shared common proto types even though the config file itself is simple. Integration role is platform-specific packaging for QNX tracing support.
