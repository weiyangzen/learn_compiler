# Research: sources/perfetto/src/android_sdk/perfetto_sdk_for_jni/tracing_sdk.cc

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/android_sdk/perfetto_sdk_for_jni/tracing_sdk.cc`
- Purpose: implements a thin C++ wrapper layer over Perfetto’s public C track-event/tracing-session ABI for Java/JNI ownership patterns.
- Important symbols: `register_perfetto`, `trace_event`, `get_process_track_uuid`, `get_thread_track_uuid`, `activate_trigger`, plus wrapper classes `Extra`, `Category`, `Flow`, `NamedTrack`, `RegisteredTrack`, `Proto`, `ProtoFieldNested`, and `Session`.
- Dependencies/integration/risks/study notes: heavily depends on `perfetto/public/*` ABI structs/functions; wrappers mostly hold raw ABI unions and publish/delete them for Java GC callbacks. Notable risks: `register_perfetto` is `std::call_once` so later calls cannot change backend choice; `trace_event` assumes non-null `extra` and mutates it by appending a null terminator; wrapper objects rely on external lifetime discipline because they store raw pointers into vectors/strings.
