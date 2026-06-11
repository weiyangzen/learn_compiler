# Research: sources/perfetto/protos/perfetto/config/android/protolog_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/android/protolog_config.proto`
Defines `ProtoLogConfig` and nested `ProtoLogGroup` for `android.protolog`, importing `protolog_common.proto` for `ProtoLogLevel`. Key controls are `tracing_mode`, repeated `group_overrides`, and `default_log_from_level`; per-group overrides can also enable `collect_stacktrace`. Integration role is fine-grained capture policy for ProtoLog streams. Risks are higher overhead and trace volume when stack traces are enabled or `ENABLE_ALL` is used.
