# Research: sources/perfetto/protos/perfetto/metrics/android/android_blocking_call.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/android_blocking_call.proto`
Defines the reusable `AndroidBlockingCall` record with count and duration aggregates in both ms and ns. No imports, so it acts as a common leaf schema reused by multiple blocking-call metrics. The duplicated unit fields are the main consistency risk.
