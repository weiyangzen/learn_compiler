# Research: sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/BusyWaitActivity.java

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/BusyWaitActivity.java`
Purpose: activity that starts a native busy-spin thread. Important logic: loads `perfettocts_native` and spawns a thread calling `runNativeBusyWait()`. Dependencies: JNI implementation in `target.cc`. Integration role: user-space workload for `linux.perf` sampling tests. Risk/study note: intentionally consumes CPU until process termination.
