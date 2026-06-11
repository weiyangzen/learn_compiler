# Research: sources/perfetto/src/android_sdk/jni/dev_perfetto_sdk_PerfettoTrace.cc

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/jni/dev_perfetto_sdk_PerfettoTrace.cc`
Implements JNI for high-level tracing operations and `Category` methods, plus `JNI_OnLoad`. It forwards to `sdk_for_jni` helpers, converts Java strings/arrays, starts/stops sessions, and registers natives for `PerfettoTrace`, nested `Category`, extra wrappers, and memory cleaner. Risks: `native_start_session` reserves but never resizes `std::vector<uint8_t>` before `GetByteArrayRegion`, which makes `data.data()` invalid for writes; session pointer conversion is also manual and must stay width-safe.
