# Research: sources/perfetto/src/java_sdk/main/LibraryAndroidManifest.xml

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/main/LibraryAndroidManifest.xml`
Purpose: minimal manifest for the reusable Android library artifact. It carries package identity and min SDK only.

Important configuration: same package `com.google.perfetto.sdk`, `minSdkVersion="31"`. Integration role: merged into consumers of `perfetto_lib`. Study note: no application/component declarations, so runtime entrypoints come from the app manifest.
