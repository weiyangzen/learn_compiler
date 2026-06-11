# Research: sources/perfetto/include/perfetto/ext/base/watchdog_noop.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/base/watchdog_noop.h`
Purpose: stub watchdog implementation for unsupported/non-watchdog builds. Important symbols: `Watchdog`, nested `Timer`, and no-op `Start`, `SetMemoryLimit`, `SetCpuLimit`, `CreateFatalTimer`. Integration role: preserves API shape without enforcement. Risk/study: code using the watchdog API may silently become non-protective on these builds.
