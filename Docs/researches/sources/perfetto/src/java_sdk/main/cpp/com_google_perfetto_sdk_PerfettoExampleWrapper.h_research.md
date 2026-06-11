# Research: sources/perfetto/src/java_sdk/main/cpp/com_google_perfetto_sdk_PerfettoExampleWrapper.h

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/main/cpp/com_google_perfetto_sdk_PerfettoExampleWrapper.h`
Purpose: small JNI header declaring `JNI_OnLoad` with C linkage guards. It exists mainly for explicit symbol declaration.

Important symbols: `JNIEXPORT jint JNI_OnLoad(JavaVM* vm, void*);`. Integration role: included by the JNI implementation target. Study note: no per-method declarations because registration is manual.
