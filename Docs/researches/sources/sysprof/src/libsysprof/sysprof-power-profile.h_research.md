# Research: sources/sysprof/src/libsysprof/sysprof-power-profile.h

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-power-profile.h`
Purpose: public constructor/getter for the power-profile instrument. Important symbols: `sysprof_power_profile_new(id)` and `sysprof_power_profile_get_id()`. Dependencies: `sysprof-instrument.h`. Integration: user-facing hook to request a profile such as performance/power-saver during profiling. Study note: profile ID is immutable after construction.
