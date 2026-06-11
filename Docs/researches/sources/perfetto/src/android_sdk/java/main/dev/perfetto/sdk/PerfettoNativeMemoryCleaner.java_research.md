# Research: sources/perfetto/src/android_sdk/java/main/dev/perfetto/sdk/PerfettoNativeMemoryCleaner.java

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/java/main/dev/perfetto/sdk/PerfettoNativeMemoryCleaner.java`
Manages native object cleanup from Java using `Cleaner`. `registerNativeAllocation` associates a Java object with a native pointer plus native free-function pointer; `FreeNativeMemoryRunnable` calls native `applyNativeFunction`; optional `AllocationStats` records alloc/free counts for tests. Integration role: all Java wrappers for native Perfetto objects rely on this to avoid explicit `close()`. Risk: cleanup is GC-timed and nondeterministic, so tests must force GC and production code must tolerate delayed frees.
