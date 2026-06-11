# Research: sources/perfetto/src/android_sdk/jni/dev_perfetto_sdk_PerfettoNativeMemoryCleaner.cc

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/jni/dev_perfetto_sdk_PerfettoNativeMemoryCleaner.cc`
Registers the single native used by `PerfettoNativeMemoryCleaner`: `applyNativeFunction(long freeFunction, long ptr)`. It converts both longs back to pointers/function pointers and invokes the free function, then registers that method against the possibly jarjar’d class name. Risk: correctness depends on function-pointer roundtripping through `jlong` and matching native deleter signatures.
