# Research: sources/perfetto/src/perfetto_cmd/config.cc

Source group: `group-007488-f99ee87c6b49`
Grouped report: `Docs/researches/groups/group-007488-f99ee87c6b49_research.md`

## `sources/perfetto/src/perfetto_cmd/config.cc`
- Purpose: converts lightweight CLI flags into a `TraceConfig`.
- Important symbols: internal parsers `SplitValueAndUnit`, `ConvertValue`, `ConvertTimeToMs`, `ConvertSizeToKb`; exported `CreateConfigFromOptions`. Special category handling adds `android.surfaceflinger.frametimeline` for `gfx`, `linux.sys_stats` for `disk`, and separate `linux.ftrace` instance for `hyp`/`hypervisor`.
- Dependencies/integration: uses tracing core `TraceConfig`/`DataSourceConfig` plus generated `FtraceConfig` and `SysStatsConfig` protos. Produces the config that `perfetto_cmd` sends to traced when `--config` is not used.
- Risks/study notes: parsing is strict about units and trailing junk; empty string means zero for sizes/time in helper layer. Multiplication is unchecked, so very large user-provided magnitudes could overflow `uint64_t` before later narrowing to protobuf integer fields.
