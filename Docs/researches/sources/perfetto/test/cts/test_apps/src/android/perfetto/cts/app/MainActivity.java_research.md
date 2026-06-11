# Research: sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/MainActivity.java

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/MainActivity.java`
Purpose: activity that starts the native malloc allocation loop. Important logic: loads `perfettocts_native`, computes the external-file progress path, and calls `runNative` on a background thread. Dependencies: JNI `target.cc`. Integration role: workload generator for native heapprofd CTS tests. Study note: progress-file contract must match helper polling in `heapprofd_test_helper.cc`.
