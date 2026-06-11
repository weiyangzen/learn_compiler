# Research: sources/perfetto/src/android_sdk/nativehelper/JNIHelp.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/nativehelper/JNIHelp.h`
Copied AOSP JNI helper collection. Important pieces are `jniRegisterNativeMethods`, exception construction/logging helpers, `ExpandableString`, stack-trace extraction, and cross-platform error-string support; it depends on `<android/log.h>`. Integration role: all JNI registration in this subset uses it. Risk: this is a large vendored utility surface, so local behavior changes from upstream may be hard to track.
