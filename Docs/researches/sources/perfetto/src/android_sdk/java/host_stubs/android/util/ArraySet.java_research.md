# Research: sources/perfetto/src/android_sdk/java/host_stubs/android/util/ArraySet.java

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/java/host_stubs/android/util/ArraySet.java`
Host stub for Android `ArraySet`, implemented as `HashSet<E>`. Purpose is compatibility for tests that only rely on `Set` semantics, not Android’s memory/layout behavior. Risk: ordering/performance characteristics differ from real `ArraySet`.
