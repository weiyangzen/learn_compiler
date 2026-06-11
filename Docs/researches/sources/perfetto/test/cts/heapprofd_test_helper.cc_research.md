# Research: sources/perfetto/test/cts/heapprofd_test_helper.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/heapprofd_test_helper.cc`
Purpose: shared CTS helper implementation for native and Java heap profiling tests. Important symbols: `ContentProviderReader`, `WaitForAppAllocationCycle`, `RandomSessionName`, `ProfileRuntime`, `ProfileStartup`, `AssertExpectedMallocsPresent`, `AssertHasSampledAllocs`, `AssertNoProfileContents`, `RunningWithNativeBridge`. Dependencies: `TestHelper`, Android property/app-control helpers, `HeapprofdConfig`, `TmpDirTree`, and trace profile protos. Integration role: encapsulates test orchestration and trace inspection logic so multiple CTS suites share identical profiling mechanics. Risks/study notes: synchronization relies on file-based progress reporting via a content provider; helper assumes app external storage and shell `content read` availability.
