# Research: sources/perfetto/src/android_sdk/jni/macros.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/jni/macros.h`
Centralizes JNI ABI compatibility macros. `PERFETTO_JNI_HOST_PARAMS` expands to nothing on Android but to `JNIEnv*, jclass` on host; `TO_MAYBE_JAR_JAR_CLASS_NAME` prepends validated `PERFETTO_JNI_JARJAR_PREFIX`; `LOG_ALWAYS_FATAL_IF` falls back to `__android_log_assert`. Study note: this file is the key to matching `@CriticalNative`/host-preprocessed signatures and jarjar class renaming.
