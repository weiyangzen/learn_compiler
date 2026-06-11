# Research: sources/perfetto/src/android_sdk/jni/BUILD.gn

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/jni/BUILD.gn`
Builds JNI source sets and two shared libraries: normal and framework-jarjar’d. Host builds add JDK include paths, a stub `<android/log.h>`, and a large set of warning suppressions; framework variant defines `PERFETTO_JNI_JARJAR_PREFIX=com/android/internal/`. Integration role: this is the ABI bridge from Java SDK classes into `perfetto_sdk_for_jni` and `libperfetto_c`. Risk: host/device code paths diverge via include paths, compile flags, and prefix macro.
