# Research: sources/perfetto/src/android_sdk/nativehelper/nativehelper_utils.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/nativehelper/nativehelper_utils.h`
Small utility header defining `DISALLOW_COPY_AND_ASSIGN` and a simple `jniThrowNullPointerException`. Purpose is support code for other copied scoped helper wrappers. Study note: it intentionally duplicates only a tiny subset needed by the local headers.
