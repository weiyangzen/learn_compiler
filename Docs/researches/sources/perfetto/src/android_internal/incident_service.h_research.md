# Research: sources/perfetto/src/android_internal/incident_service.h

Source group: `group-007482-2f4ef81cd275`
Grouped report: `Docs/researches/groups/group-007482-2f4ef81cd275_research.md`

## `sources/perfetto/src/android_internal/incident_service.h`
Declares exported `StartIncidentReport(const char*, const char*, int)`. It is a small ABI shim around incident report submission with no Android includes. Study note: parameter name in header is `privacy_level`, implementation uses `privacy_policy`; ABI is unaffected.
