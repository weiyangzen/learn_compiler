# Research: sources/perfetto/src/java_sdk/test/TestLibraryAndroidManifest.xml

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/test/TestLibraryAndroidManifest.xml`
Purpose: minimal manifest for the Java test library component. It only establishes package and SDK floor.

Important configuration: package `com.google.perfetto.sdk.test`, `minSdkVersion="31"`. Integration role: merged into the test library/test app build graph. Study note: no instrumentation tag here because that lives in the app manifests.
