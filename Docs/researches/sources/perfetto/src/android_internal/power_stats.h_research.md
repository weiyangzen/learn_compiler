# Research: sources/perfetto/src/android_internal/power_stats.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/power_stats.h`
Defines the exported power-stats ABI: `RailDescriptor`, `RailEnergyData`, `EnergyConsumerInfo`, `EnergyEstimationBreakdown`, `PowerEntityState`, `PowerEntityStateResidency`, constant `ALL_UIDS_FOR_CONSUMER`, and six exported getters. Integration role: stable plain-C structs shield callers from HAL/AIDL types. Study note: this header encodes the unit conventions, so consumers must respect ms and uWs fields exactly.
