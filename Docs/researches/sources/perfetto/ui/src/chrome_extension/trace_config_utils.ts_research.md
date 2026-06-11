# Research: sources/perfetto/ui/src/chrome_extension/trace_config_utils.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/chrome_extension/trace_config_utils.ts`
Helpers for parsing trace config protos and version-gating Chrome feature support. `extractTraceConfig()`, `browserAboveMinimumVersion()`, `browserSupportsPerfettoConfig()`, `browserSupportsTrackEventDescriptor()`, and `hasSystemDataSourceConfig()` are the main exports. Risks include UA-string parsing fragility and the catch block assuming `e.message` exists.
