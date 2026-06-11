# Research: sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/NoopActivity.java

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/test_apps/src/android/perfetto/cts/app/NoopActivity.java`
Purpose: trivial activity used where tests only need the app process alive and initialized. Important symbol: empty `onCreate`. Dependencies: none beyond Android activity base class. Integration role: low-noise target for Java heap graph dumps or process-start synchronization. Study note: useful control case when workload generation is unnecessary.
