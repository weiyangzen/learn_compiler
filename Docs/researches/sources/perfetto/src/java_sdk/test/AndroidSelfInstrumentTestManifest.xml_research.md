# Research: sources/perfetto/src/java_sdk/test/AndroidSelfInstrumentTestManifest.xml

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/test/AndroidSelfInstrumentTestManifest.xml`
Purpose: manifest used for self-instrument test packaging metadata in one build path. It points instrumentation at the test package itself.

Important configuration: package `com.google.perfetto.sdk.test`, `AndroidJUnitRunner`, `targetPackage="com.google.perfetto.sdk.test"`, `minSdkVersion="31"`. Integration role: referenced as `android_bp_test_manifest` by the instrumentation target. Study note: this differs intentionally from the normal test manifest below.
