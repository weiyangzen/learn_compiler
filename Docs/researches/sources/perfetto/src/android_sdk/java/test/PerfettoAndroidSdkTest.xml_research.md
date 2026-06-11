# Research: sources/perfetto/src/android_sdk/java/test/PerfettoAndroidSdkTest.xml

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_sdk/java/test/PerfettoAndroidSdkTest.xml`
Tradefed test config for `perfetto_trace_instrumentation_test.apk`. It installs the APK through `SuiteApkInstaller` with cleanup and runs package `dev.perfetto.sdk.test` via `AndroidJUnitTest`. Study note: this is purely execution wiring, not SDK behavior.
