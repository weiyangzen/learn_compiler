# Research: sources/perfetto/test/cts/art_module/AndroidTest.xml

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/art_module/AndroidTest.xml`
Purpose: specialized CTS module config for ART-related Perfetto tests. Important configuration: similar APK/preparer setup as the main CTS module, but pushes `CtsHeapprofdJavaCtsTest`, declares `mainline-param` for ART, and adds module controllers for ART Mainline presence and SDK 31+. Dependencies: Tradefed mainline module controllers and ART-updatable devices. Integration role: gates Java heap/ART profiling tests to compatible devices. Risk/study note: runtime depends both on Android version and presence of specific ART package names.
