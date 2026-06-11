# Research: sources/perfetto/ui/src/plugins/com.android.AndroidLongBatteryTracing/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidLongBatteryTracing/index.ts`
- Purpose: large feature plugin that builds battery/network/wakeup/cpu/device-state tracks from many Android stdlib and google3 modules.
- Key symbols/config: SQL constants such as `PACKAGE_LOOKUP`, `NETWORK_SUMMARY`, `RADIO_TRANSPORT_TYPE`, `KERNEL_WAKELOCKS_STATSD`, `HIGH_CPU`; helper methods `addBatteryStatsState`, `addDeviceState`, `addNetworkSummary`, `addAtomCounters`, `addAtomSlices`, `addWakeups`, `addHighCpu`.
- Dependencies: `AndroidLongBatterySupport`, `StandardGroupsPlugin`, many trace-processor modules (`android.battery_stats`, `android.suspend`, `android.network_packets`, google3 telemetry extractors, etc.), `SourceDataset`.
- Integration role: orchestrates a large battery-analysis workspace by conditionally materializing tracks based on discovered features.
- Risks/study notes: many SQL strings interpolate names directly from query results; several helper calls in `addNetworkSummary()` are not awaited, so track creation may race or continue in background; this file is a key map of domain-specific data transformations rather than UI logic.
