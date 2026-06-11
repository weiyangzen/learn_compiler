# Research: sources/perfetto/src/android_internal/incident_service.cc

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/incident_service.cc`
Minimal wrapper for Android incident reports. `StartIncidentReport` validates privacy policy and destination package/class, builds `AIncidentReportArgs`, hardcodes section `3026` (`system_trace` only), submits the report, and returns `err == 0`. Risk: behavior is intentionally narrow and policy values outside the two accepted constants are rejected.
