# Research: sources/perfetto/src/android_sdk/nativehelper/scoped_local_ref.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/nativehelper/scoped_local_ref.h`
Template RAII holder for JNI local references with move support, `reset`, and `release`. It underpins convenience helpers in `utils.h`. Study note: copy is disabled, so APIs expect explicit ownership transfer.
