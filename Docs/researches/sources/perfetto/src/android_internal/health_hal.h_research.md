# Research: sources/perfetto/src/android_internal/health_hal.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/health_hal.h`
Exports the health shim ABI: enum `BatteryCounter` and `GetBatteryCounter`. Integration role is to let traced probes request a narrow set of battery metrics without direct HAL dependencies. Study note: the enum values are part of the cross-library ABI contract.
