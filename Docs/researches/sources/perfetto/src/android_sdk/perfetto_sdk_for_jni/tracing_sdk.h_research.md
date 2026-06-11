# Research: sources/perfetto/src/android_sdk/perfetto_sdk_for_jni/tracing_sdk.h

Source group: `group-007483-c78133e71a74`
Grouped report: `Docs/researches/groups/group-007483-c78133e71a74_research.md`

## `sources/perfetto/src/android_sdk/perfetto_sdk_for_jni/tracing_sdk.h`
- Purpose: declares the JNI-managed native tracing API and documents the ownership model where Java/`NativeAllocationRegistry` frees native objects via `delete_*` callbacks.
- Important symbols/config: `DISALLOW_COPY_AND_ASSIGN` macro; free functions for registration, event emission, UUID lookup, and trigger activation; wrapper classes around Perfetto HL extras, categories, tracks, proto fields, and `Session`.
- Dependencies/integration/risks/study notes: includes public track-event/session ABI headers directly, so it is part of the native interface surface. Study the raw `get()` accessors: Java-side code is expected to fill ABI unions correctly, which makes correctness depend on exact field/type initialization rather than type-safe C++ constructors.
