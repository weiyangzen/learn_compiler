# Research: sources/perfetto/src/android_sdk/java/host_stubs/android/system/SystemCleaner.java

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/java/host_stubs/android/system/SystemCleaner.java`
Host replacement for Android’s process-wide cleaner. Exposes a singleton `java.lang.ref.Cleaner` via `cleaner()`. This is used by `PerfettoNativeMemoryCleaner` in host tests. Study note: host support assumes JDK 9+.
