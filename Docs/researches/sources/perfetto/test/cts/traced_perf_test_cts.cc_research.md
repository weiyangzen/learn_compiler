# Research: sources/perfetto/test/cts/traced_perf_test_cts.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/traced_perf_test_cts.cc`
Purpose: CTS validation for `linux.perf` sampling permissions and kernel/user stack visibility. Important symbols: `HasPerfLsmHooks`, local `RandomSessionName`, `CollectTrace`, `ProfileSystemWide`, `AssertHasSampledStacksForPid`, `AssertNoStacksForPid`, and tests for app types, platform process, and kernel callstack symbolization. Dependencies: Android app-control helpers, perf/profiling protos, `TestHelper`, and interned-data/perf-sample trace packets. Integration role: end-to-end policy spec for perf sampling on Android builds. Risks/study notes: many tests skip without kernel LSM hooks; user-build expectations intentionally require skipped/unwound samples rather than total absence of perf packets.
