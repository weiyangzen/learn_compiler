# Research: sources/sysprof/src/libsysprof/sysprof-diagnostic-private.h

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-diagnostic-private.h`
Internal constructor surface for `SysprofDiagnostic`; only visible symbol is `_sysprof_diagnostic_new(domain, message, fatal)`. Integration is intentionally private, so callers are expected to build diagnostics inside `libsysprof` rather than through public setters.
