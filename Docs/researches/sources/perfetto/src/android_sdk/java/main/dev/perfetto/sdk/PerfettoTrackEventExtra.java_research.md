# Research: sources/perfetto/src/android_sdk/java/main/dev/perfetto/sdk/PerfettoTrackEventExtra.java

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/java/main/dev/perfetto/sdk/PerfettoTrackEventExtra.java`
Defines Java wrappers for each native extra/proto component: `Flow`, `NamedTrack`, `CounterTrack`, `Counter`, `Arg`, `Proto`, `Field`, `FieldNested`, plus root `PerfettoTrackEventExtra`. Every wrapper owns a native pointer registered with `PerfettoNativeMemoryCleaner` and exposes only the public pointer needed by the native emission layer. Study note: separation between metadata pointer and exported extra pointer is central to the ABI between Java and JNI.
