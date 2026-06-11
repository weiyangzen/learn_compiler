# Research: sources/perfetto/src/android_sdk/java/host_stubs/android/os/Process.java

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/java/host_stubs/android/os/Process.java`
Host-JVM stub for `android.os.Process`. Only `myTid()` is implemented, returning `Thread.currentThread().getId()` cast to `int`. Integration role: lets SDK tests compile/run off-device while preserving the “stable per-thread int” property. Risk: JVM thread id is not Linux TID and may truncate.
