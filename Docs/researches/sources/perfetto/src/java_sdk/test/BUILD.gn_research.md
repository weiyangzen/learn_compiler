# Research: sources/perfetto/src/java_sdk/test/BUILD.gn

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/test/BUILD.gn`
Purpose: GN build for Android instrumentation tests covering the Java SDK sample. It defines a test library, test APK, and instrumentation runner target.

Important configuration: `perfetto_android_library("perfetto_test_lib")` with `SimpleInstrumentationTest.java`, deps on Android test common support and `../main:perfetto_lib`; `perfetto_android_app("perfetto_java_sdk_test_app")`; `perfetto_android_instrumentation_test("perfetto_java_sdk_instrumentation_test")` referencing both app/test app plus tradefed manifest/config. Integration role: complete Android test packaging pipeline. Risk/study note: whole block is gated by `enable_perfetto_android_java_sdk`.
