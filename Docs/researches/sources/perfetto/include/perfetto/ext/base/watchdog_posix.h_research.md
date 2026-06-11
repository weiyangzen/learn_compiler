# Research: sources/perfetto/include/perfetto/ext/base/watchdog_posix.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/watchdog_posix.h`
Purpose: real watchdog implementation for POSIX-supported builds, enforcing fatal timers and CPU/RSS guardrails. Important symbols: `ProcStat`, `ReadProcStat`, `Watchdog::TimerData`, `Watchdog::Timer`, `WindowedInterval`, `Start`, `SetMemoryLimit`, `SetCpuLimit`, and watchdog thread/timerfd machinery. Dependencies/integration: uses `TaskRunner` for optional fatal-handler posting, `ScopedPlatformHandle`, monotonic/boot/cpu clocks, and internal sampling windows. Risks/study: this code is policy-critical; window sizing must match polling interval, timers are process-crashing guardrails, and handler grace-period behavior affects failure reporting.
