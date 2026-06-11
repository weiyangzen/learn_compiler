# Research: sources/perfetto/src/java_sdk/main/cpp/com_google_perfetto_sdk_PerfettoExampleWrapper.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/main/cpp/com_google_perfetto_sdk_PerfettoExampleWrapper.cc`
Purpose: JNI registration/bridge layer exposing native functions to `PerfettoExampleWrapper.java`. It adapts Java strings to C++ and calls `run_main`.

Important symbols: `Java_com_google_perfetto_sdk_PerfettoExampleWrapper_runPerfettoMain`, `...incrementIntCritical`, static `JNINativeMethod myMethods[]`, and `JNI_OnLoad` with `FindClass`/`RegisterNatives`. Dependencies: JNI and `example.h`. Integration role: explicit native registration rather than relying on name-based discovery alone. Risks/study notes: `GetStringUTFChars` return value is not null-checked; `incrementIntCritical` is registered as a normal native despite Java using `@CriticalNative`, so correctness depends on compatible registration/signature conventions.
