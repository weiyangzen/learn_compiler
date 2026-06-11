# Research: sources/perfetto/src/android_sdk/jni/dev_perfetto_sdk_PerfettoTrackEventExtra.cc

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/jni/dev_perfetto_sdk_PerfettoTrackEventExtra.cc`
Large JNI implementation for all event-extra wrapper classes. Core logic includes `StringBuffer`, a thread-local UTF-16 to 8-bit conversion/cache optimized for short strings, and JNI setters that mutate native high-level Perfetto structs before `trace_event()` emits and resets the buffer. Integration role: this file is the performance-critical marshalling layer between Java builder objects and native SDK structs. Risks: non-ASCII characters are lossy-mapped to `?`, string lifetimes rely on thread-local buffers surviving until emit, and host/device ABI shims must match annotation preprocessing.
