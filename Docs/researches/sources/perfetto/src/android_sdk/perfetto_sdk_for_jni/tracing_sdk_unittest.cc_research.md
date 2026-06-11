# Research: sources/perfetto/src/android_sdk/perfetto_sdk_for_jni/tracing_sdk_unittest.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/android_sdk/perfetto_sdk_for_jni/tracing_sdk_unittest.cc`
- Purpose: end-to-end test for the JNI wrapper path using an in-process tracing session and decoded Perfetto trace protos.
- Important symbols: helpers `StartTracing`, `StopTracing`, `packet_to_string`, and test `TracingSdkForJniTest.mySimpleTest`, which emits a slice begin/end with two debug annotations.
- Dependencies/integration/risks/study notes: depends on shared-lib test helpers and generated trace protos; validates category registration, event emission, interned names/categories, and debug annotation payloads. Coverage is narrow: one happy-path slice flow, no negative tests around ownership, unregistration, counters, tracks, or proto extras.
