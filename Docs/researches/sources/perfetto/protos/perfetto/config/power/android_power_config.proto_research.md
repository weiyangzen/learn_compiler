# Research: sources/perfetto/protos/perfetto/config/power/android_power_config.proto

Source group: `group-007472-7df230659b7c`
Grouped report: `Docs/researches/groups/group-007472-7df230659b7c_research.md`

## `sources/perfetto/protos/perfetto/config/power/android_power_config.proto`
Purpose: defines configuration for the `android.power` data source, controlling battery polling and optional power telemetry categories.

Important symbols/configuration:
- `AndroidPowerConfig.BatteryCounters` enum selects battery metrics: charge, percent, current, average current, voltage.
- `battery_poll_ms` controls sampling cadence.
- `battery_counters` is an explicit allowlist of battery counters to collect.
- `collect_power_rails` enables per-rail measurements where supported.
- `collect_energy_estimation_breakdown` and `collect_entity_state_residency` gate newer Android power breakdown features.

Dependencies/integration role:
- Referenced from `DataSourceConfig.android_power_config` in the merged schema.
- No imports; all semantics are self-contained and consumed by the Android power producer.
- Version comments indicate behavior depends on platform support, especially Android S/U features.

Risks:
- `proto2` optional fields mean absence delegates defaults to producer implementation; callers need to know whether “unset” differs from explicit `false`.
- Polling frequency can affect overhead; the schema itself does not enforce safe bounds.
- Breakdown fields are capability-sensitive; configs may serialize cleanly but no-op on older builds.

Study notes:
- This is a small capability toggle proto rather than a full policy language.
- The enum is deliberately narrow: it controls only battery counters, while the boolean flags unlock broader power subsystems.
