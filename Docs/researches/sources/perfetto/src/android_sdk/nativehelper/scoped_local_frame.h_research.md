# Research: sources/perfetto/src/android_sdk/nativehelper/scoped_local_frame.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/nativehelper/scoped_local_frame.h`
RAII wrapper over `PushLocalFrame(128)` / `PopLocalFrame(nullptr)`. Integration role: bounded JNI local reference management for callers that need it. Risk: frame size is fixed at 128.
