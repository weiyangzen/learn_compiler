# Research: sources/perfetto/test/cts/art_module/heapprofd_java_test_cts.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/art_module/heapprofd_java_test_cts.cc`
Purpose: CTS coverage for ART/Java heap profiling and OOM-triggered heap dumps. Important symbols: `SupportsOomHeapDump`, `ProfileHeapGraphRuntime`, `TriggerOomHeapDump`, `AssertGraphPresent`, `AssertNoProfileContents`, and tests across debuggable/profileable/release apps plus PID targeting. Dependencies: `TestHelper`, Android app-control utilities, JavaHprof config proto, heap graph/profile protos, and shared heapprofd helper conventions. Integration role: validates ART’s Java heap dump integration with Perfetto under different app visibility rules. Risks/study notes: tests are timing-sensitive (`sleep(1)`/`sleep(500ms)`), and user-build behavior intentionally expects empty profile content for disallowed apps.
