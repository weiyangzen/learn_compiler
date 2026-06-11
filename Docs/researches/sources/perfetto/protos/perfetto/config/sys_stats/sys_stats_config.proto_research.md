# Research: sources/perfetto/protos/perfetto/config/sys_stats/sys_stats_config.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/config/sys_stats/sys_stats_config.proto`
Defines `SysStatsConfig` for polling `/proc`/`/sys` counters with per-source periods and selected counter enums. It imports `common/sys_stats_counters.proto` for `MeminfoCounters` and `VmstatCounters`, and defines local `StatCounters`. Integration role is scheduling and scoping kernel/system polling; the key risk is that timing constraints are comment-only (`>10ms`, integer multiples), so validation must exist elsewhere.
