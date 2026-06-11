# Research: sources/perfetto/src/android_sdk/java/host_stubs/dalvik/annotation/optimization/CriticalNative.java

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/java/host_stubs/dalvik/annotation/optimization/CriticalNative.java`
Host stub annotation for ART’s `@CriticalNative`. It has `CLASS` retention and method target only; on host it is a no-op marker used to satisfy `javac`. Integration role ties directly to JNI signature shims in `macros.h`. Risk: host/device ABI differences are handled elsewhere, not by this annotation.
