# Research: sources/perfetto/src/android_sdk/nativehelper/BUILD.gn

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/nativehelper/BUILD.gn`
Packages copied `libnativehelper` headers as a `source_set("nativehelper")`. No compilation logic beyond surfacing the header-only support files. Integration role: dependency for JNI code that wants AOSP-style helper utilities in standalone builds.
