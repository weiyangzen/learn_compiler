# Research: sources/perfetto/src/android_internal/power_stats.cc

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/power_stats.cc`
Largest Android internal bridge here; abstracts legacy HAL and AIDL power stats behind `PowerStatsDataProvider`. `GetDataProvider()` chooses AIDL if declared, else HAL; exported functions forward to provider methods. HAL path supports rails and rail energy only, while AIDL path also exposes energy consumers, per-UID energy attribution, entity states, and residencies, resetting cached service on `DEAD_OBJECT`. Risks: provider selection is sticky after first call, HAL coverage is partial, and many APIs silently truncate to caller buffer size.
