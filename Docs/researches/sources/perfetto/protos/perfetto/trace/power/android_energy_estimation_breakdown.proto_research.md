# Research: sources/perfetto/protos/perfetto/trace/power/android_energy_estimation_breakdown.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/power/android_energy_estimation_breakdown.proto`
Purpose: models Android ODPM energy-consumer results in trace form. Important symbols: `AndroidEnergyEstimationBreakdown`, nested `EnergyUidBreakdown`, `energy_consumer_descriptor`, `energy_consumer_id`, total `energy_uws`, and per-UID attribution. Dependencies: imports `AndroidEnergyConsumerDescriptor` from common protos. Integration role: emitted as `TracePacket.android_energy_estimation_breakdown`. Risks/study: descriptor must appear early in a session; consumers need to reconcile `energy_consumer_id` with descriptor IDs and tolerate partial per-UID attribution.
