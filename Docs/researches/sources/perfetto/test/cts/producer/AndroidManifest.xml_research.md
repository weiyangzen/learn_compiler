# Research: sources/perfetto/test/cts/producer/AndroidManifest.xml

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/cts/producer/AndroidManifest.xml`
Purpose: manifest for the CTS producer app that hosts fake producers in an activity, normal service, and isolated service. Important config: `FOREGROUND_SERVICE` permission, exported launcher activity, one standard service, one `isolatedProcess` service. Dependencies: corresponding Java classes and JNI library. Integration role: supplies producer processes with distinct Android process/security models for CTS consumer/producer integration tests. Risk/study note: service export defaults are not declared; test launch relies on in-app activity startup.
