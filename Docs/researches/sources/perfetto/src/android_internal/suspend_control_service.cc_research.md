# Research: sources/perfetto/src/android_internal/suspend_control_service.cc

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/suspend_control_service.cc`
Implements wakelock stats retrieval via `ISuspendControlServiceInternal`. `MaybeGetService` blocks on `"suspend_control_internal"`, `GetKernelWakelocks` asks for total-time plus kernel-wakelock-filtered stats, fills caller structs, and resets the cached binder on dead object. Notably it writes a synthetic `"dead"` wakelock entry when the service dies. Risk: that sentinel side effect changes output even on failure and the singleton service cache is global.
