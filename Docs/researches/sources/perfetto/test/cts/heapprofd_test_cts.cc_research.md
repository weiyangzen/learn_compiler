# Research: sources/perfetto/test/cts/heapprofd_test_cts.cc

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/heapprofd_test_cts.cc`
Purpose: CTS tests for native heap profiling permissions and visibility. Important symbols: sampling constants, `SKIP_WITH_NATIVE_BRIDGE`, runtime/startup tests for debuggable/profileable/release/nonprofileable apps, and platform-process profiling of `traced_probes`. Dependencies: `ProfileRuntime/ProfileStartup` and assertion helpers from `heapprofd_test_helper.h`, Android app utilities, `HeapprofdConfig` and `ProcessStatsConfig` protos. Integration role: behavioral spec for who may be profiled and what data should be visible on user vs non-user builds. Risks/study notes: explicitly skips native-bridge cases because unwind stacks are unreliable there; tests depend on fixed allocation size matching the app JNI code.
