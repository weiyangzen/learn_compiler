# Research: sources/perfetto/test/cts/reporter/app/AndroidManifest.xml

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/reporter/app/AndroidManifest.xml`
Purpose: manifest for the CTS trace-report receiver app. Important config: package `android.perfetto.cts.reporter`, `DUMP` and `PACKAGE_USAGE_STATS` permissions, service `PerfettoReportService` bound with `android.permission.BIND_TRACE_REPORT_SERVICE`. Dependencies: Android framework trace reporting. Integration role: destination app for `android_report_config` uploads. Risk/study note: the service is only meaningful when the framework invokes it.
