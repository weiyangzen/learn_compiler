# Research: sources/perfetto/src/android_sdk/jni/host_stubs/android/log.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/jni/host_stubs/android/log.h`
Host shim for Android `liblog`. It defines `android_LogPriority`, `__android_log_print`, `__android_log_write`, and `__android_log_assert`, all routed to `stderr`, aborting on fatal priority. Integration role: required by JNI/nativehelper code when building host tests without real liblog. Risk: semantics are intentionally simplified.
