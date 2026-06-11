# Research: sources/perfetto/protos/perfetto/config/interceptors/console_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/interceptors/console_config.proto`
Defines `ConsoleConfig` for the console interceptor. Important symbols are `Output` (`STDOUT`, `STDERR`) and `enable_colors`. Integration role is sink-specific rendering behavior used through `InterceptorConfig.console_config`. Risk is minor and mostly operational: console output is not a trace buffer and may be lossy or environment-dependent.
