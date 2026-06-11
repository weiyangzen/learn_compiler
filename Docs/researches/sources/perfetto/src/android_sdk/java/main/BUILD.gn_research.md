# Research: sources/perfetto/src/android_sdk/java/main/BUILD.gn

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/java/main/BUILD.gn`
Builds the Java SDK library and a simple app wrapper. `perfetto_trace_lib` packages four Java sources, depends on error-prone annotations and `libperfetto_jni`, and sets Android.bp naming/jarjar configuration; `perfetto_trace_app` wraps the library with the same manifest. Risk: jarjar suffix/config implies the framework-facing artifact may have renamed packages/classes and must stay aligned with JNI registration prefixes.
