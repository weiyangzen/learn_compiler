# Research: sources/perfetto/src/traced/probes/power/android_power_data_source.cc

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/power/android_power_data_source.cc`
Implements the `android.power` probe: decodes `AndroidPowerConfig`, dynamically loads Android-internal HAL helpers, polls on a task runner, and emits battery counters, power rails, energy-estimation breakdowns, and entity state residency packets. Important symbols: `DynamicLibLoader`, `kMinPollIntervalMs`, `kDefaultPollIntervalMs`, descriptor flag `kHandlesIncrementalState`, `session_uuid_`, `should_emit_descriptors_`, and the four `Write*` methods; packet sequencing uses `SEQ_INCREMENTAL_STATE_CLEARED`/`SEQ_NEEDS_INCREMENTAL_STATE`. Dependencies are `android_internal` lazy-loaded APIs, `TraceWriter`, boot/wall clock helpers, and multiple power protobufs; risks/study notes: fixed-size caps (`kMaxNumRails`, `kMaxNumEnergyConsumer`, `kMaxNumPowerEntities`) can truncate newer devices, descriptor emission is stateful and easy to regress, and `WriteEnergyEstimationBreakdown` assumes `ALL_UIDS_FOR_CONSUMER` ordering semantics from the provider.
