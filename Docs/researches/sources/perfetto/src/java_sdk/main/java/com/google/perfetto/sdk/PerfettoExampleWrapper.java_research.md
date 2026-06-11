# Research: sources/perfetto/src/java_sdk/main/java/com/google/perfetto/sdk/PerfettoExampleWrapper.java

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/main/java/com/google/perfetto/sdk/PerfettoExampleWrapper.java`
Purpose: Java façade around the JNI library. It centralizes library loading and exposes the sample native methods.

Important symbols: static `System.loadLibrary("perfetto_jni_wrapper_lib")`, `doRunPerfettoMain`, private native `runPerfettoMain`, and `@CriticalNative public static native int incrementIntCritical(int value)`. Integration role: only Java entrypoint used by app and tests. Risks/study notes: `doRunPerfettoMain` instantiates a wrapper object only to invoke an instance native; `@CriticalNative` has ABI/runtime constraints and should stay in sync with the C registration path.
