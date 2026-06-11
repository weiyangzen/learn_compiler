# Research: sources/perfetto/test/cts/reporter/AndroidTest.xml

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/reporter/AndroidTest.xml`
Purpose: Tradefed config for the Perfetto reporter CTS module. Important configuration: installs only `CtsPerfettoReporterApp.apk`, clears app data before and after tests, pushes `CtsPerfettoReporterTestCases`, 40 s native timeout. Dependencies: reporter app packaging and native test binary. Integration role: isolates trace-report-service delivery tests. Study note: explicit `pm clear` works around Tradefed reinstall behavior so persisted reported traces do not pollute later runs.
