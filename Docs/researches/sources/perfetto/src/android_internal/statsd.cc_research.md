# Research: sources/perfetto/src/android_internal/statsd.cc

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/statsd.cc`
Wraps statsd subscription APIs. `AddAtomSubscription` ensures binder threadpool startup before calling `AStatsManager_addSubscription`, then `RemoveAtomSubscription` and `FlushAtomSubscription` forward directly. Dependency-wise it needs binder process state plus `stats_subscription.h`. Risk: callback type is reinterpret-cast to platform API type, so ABI mismatches would be fatal.
