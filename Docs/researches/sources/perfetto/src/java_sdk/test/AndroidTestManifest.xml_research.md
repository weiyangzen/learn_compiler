# Research: sources/perfetto/src/java_sdk/test/AndroidTestManifest.xml

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/test/AndroidTestManifest.xml`
Purpose: instrumentation manifest for the test APK that targets the sample app package. It defines how Android runs the test app against the main app.

Important configuration: package `com.google.perfetto.sdk.test`, runner `AndroidJUnitRunner`, `targetPackage="com.google.perfetto.sdk"`, `minSdkVersion="31"`. Integration role: manifest for `perfetto_java_sdk_test_app`. Study note: the distinction between target package here and self-instrument manifest above is easy to miss.
