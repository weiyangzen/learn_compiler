# Research: sources/perfetto/test/cts/AndroidTest.xml

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/AndroidTest.xml`
Purpose: Tradefed/CTS module definition for native Perfetto CTS tests. Important configuration: installs several test APKs, pushes `CtsPerfettoTestCases`, enables `persist.traced_perf.enable`, pushes and invokes `perfetto_device_preparer.sh`, runs GTest from `/data/local/tmp` with 180 s timeout. Dependencies: Tradefed target preparers, device shell access, packaged APK/native binaries. Integration role: orchestration layer for running device-side CTS coverage. Risk/study note: environment setup is split across multiple preparers, so failures can come from packaging or device state before the test binary even runs.
