# Research: sources/perfetto/test/vts/AndroidTest.xml

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/test/vts/AndroidTest.xml`
Purpose: Tradefed/VTS module configuration for native Perfetto test cases on Android devices. Important configuration pushes `VtsPerfettoTestCases` to `/data/local/tmp`, marks the suite as `vts`, sets module name, runtime hint, and a 10s native test timeout. Dependencies are Tradefed classes `FilePusher` and `GTest`. Integration role: packaging/execution glue for vendor/device-side validation rather than source-level logic. Risk: timeout and device path are fixed here, so slower devices or renamed artifacts would fail at harness level.
