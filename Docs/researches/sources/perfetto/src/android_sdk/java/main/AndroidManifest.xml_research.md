# Research: sources/perfetto/src/android_sdk/java/main/AndroidManifest.xml

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/java/main/AndroidManifest.xml`
Manifest for the SDK library/app package `dev.perfetto.sdk`. It sets `minSdkVersion="33"` and contains an otherwise empty `<application>`. Integration role: shared manifest for both `perfetto_trace_lib` and `perfetto_trace_app`. Study note: API surface is intentionally Android 13+ only here.
