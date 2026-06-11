# Research: sources/perfetto/src/java_sdk/test/PerfettoJavaSdkTest.xml

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/java_sdk/test/PerfettoJavaSdkTest.xml`
Purpose: Tradefed configuration for running the instrumentation APK. It tells the test harness what APK to install and what package to execute.

Important configuration: `SuiteApkInstaller` with `cleanup-apks=true` and `test-file-name=perfetto_java_sdk_instrumentation_test.apk`; `AndroidJUnitTest` package `com.google.perfetto.sdk.test`. Integration role: Android build/test infra metadata, not runtime code. Study note: package must stay aligned with manifests and Java package declarations.
