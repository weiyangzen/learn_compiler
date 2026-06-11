# Research: sources/perfetto/src/java_sdk/main/BUILD.gn

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/main/BUILD.gn`
Purpose: GN build entry for the Java SDK sample library and app. It is gated behind `enable_perfetto_android_java_sdk`.

Important configuration: `perfetto_android_library("perfetto_lib")` packages `PerfettoExampleWrapper.java` and depends on JNI target `cpp:perfetto_example_jni_lib`; `perfetto_android_app("perfetto_java_sdk_app")` builds `MainActivity.java` plus resources and depends on `:perfetto_lib`. Integration role: wires Java/JNI sample artifacts into Android builds. Risk/study note: library and app manifests are separate, which matters for test packaging and manifest merging.
