# Research: sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/JavaOomActivity.java

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/JavaOomActivity.java`
Purpose: Java workload that intentionally triggers `OutOfMemoryError`. Important logic: waits 500 ms to reduce fork/lock hazards, allocates `new byte[Integer.MAX_VALUE]`, touches the array to avoid optimizer removal, swallows `OutOfMemoryError`. Dependencies: ART behavior and Android logging. Integration role: drives the OOM-triggered Java heap dump path. Risk/study note: comments explicitly document the known fork-with-multithreaded-process fragility being worked around.
