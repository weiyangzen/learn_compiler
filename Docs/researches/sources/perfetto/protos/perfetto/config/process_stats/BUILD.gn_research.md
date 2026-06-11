# Research: sources/perfetto/protos/perfetto/config/process_stats/BUILD.gn

Source group: `group-007472-7df230659b7c`
Grouped report: `Docs/researches/groups/group-007472-7df230659b7c_research.md`

## `sources/perfetto/protos/perfetto/config/process_stats/BUILD.gn`
Purpose: GN registration for the process stats config proto.

Important symbols/configuration:
- Imports shared proto GN logic.
- Generates code for `process_stats_config.proto` only.

Dependencies/integration role:
- Makes `ProcessStatsConfig` available to codegen and merged schema assembly.
- Fits the same one-directory/one-proto-target convention as the power and priority-boost directories.

Risks:
- Minimal; any future split of process stats config into multiple files would require updating `sources`.

Study notes:
- This is build metadata, not trace behavior; the interesting logic is in the schema below.
