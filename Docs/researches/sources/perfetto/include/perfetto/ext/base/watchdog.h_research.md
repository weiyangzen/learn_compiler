# Research: sources/perfetto/include/perfetto/ext/base/watchdog.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/watchdog.h`
Purpose: platform-selecting public watchdog API plus shared crash-reason metadata. Important symbols/config: `WatchdogCrashReason`, `WatchdogCrashInfo`, default CPU/memory limits, and `RunTaskWithWatchdogGuard`. Dependencies/integration: includes either `watchdog_posix.h` or `watchdog_noop.h` depending on `PERFETTO_WATCHDOG`. Study note: this header is the policy-facing layer; actual enforcement behavior is in the platform-specific implementation.
