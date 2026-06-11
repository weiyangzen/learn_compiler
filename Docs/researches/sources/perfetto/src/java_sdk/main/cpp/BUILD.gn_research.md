# Research: sources/perfetto/src/java_sdk/main/cpp/BUILD.gn

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/main/cpp/BUILD.gn`
Purpose: GN target for the JNI bridge library used by the Java SDK sample. It compiles the native wrapper and tracing example against `libperfetto_c`.

Important configuration: `perfetto_android_jni_library("perfetto_example_jni_lib")`, binary name `libperfetto_jni_wrapper_lib.so`, `bazel_linkopts = "-llog"`, and deps on shared defaults plus `src/shared_lib:libperfetto_c`. Integration role: produces the `.so` loaded from Java. Risk/study note: binary name must match `System.loadLibrary("perfetto_jni_wrapper_lib")`.
