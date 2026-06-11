# Research: sources/sysprof/src/libsysprof-capture/sysprof-capture.h

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-capture.h`
- Purpose: umbrella include for the libsysprof-capture public API.
- Important symbols/configuration: temporarily defines `SYSPROF_CAPTURE_INSIDE`, then re-exports address, condition, cursor, reader, writer, collector, clock, platform, version, and version-macro headers.
- Dependencies/integration: this is the normal top-level include used by tests and external tools in this subset.
- Risks/study notes: no logic here; the main study value is understanding header layering and which modules are considered part of the public surface.
