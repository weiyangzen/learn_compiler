# Research: sources/perfetto/protos/perfetto/config/android/app_wakelock_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/android/app_wakelock_config.proto`
Defines `AppWakelocksConfig` for `android.app_wakelocks`. Core knobs are `write_delay_ms` for batching/trace size tradeoff, `filter_duration_below_ms` for dropping short wakelocks, and `drop_owner_pid` for reducing interning cardinality. Integration role is trace volume shaping rather than source enablement semantics. Risks are lossy output if filtering is too high or if `drop_owner_pid` removes needed attribution; comments also note threshold should stay below the trace flush period.
