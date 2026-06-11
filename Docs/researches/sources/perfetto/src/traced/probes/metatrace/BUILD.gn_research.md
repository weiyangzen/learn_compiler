# Research: sources/perfetto/src/traced/probes/metatrace/BUILD.gn

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/metatrace/BUILD.gn`
Purpose: GN build definition for the metatrace datasource. It depends on tracing core and service because it bridges probe lifecycle with the service-side `MetatraceWriter`.

Integration role: packages `metatrace_data_source.{cc,h}` as a probe source set. Study note: there is no dedicated unittest target in this snippet.
