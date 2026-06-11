# Research: sources/sysprof/src/libsysprof/sysprof-controlfd-instrument-private.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-controlfd-instrument-private.h`
- Purpose: private declaration for the control-FD instrument used to ingest capture data from spawned targets.
- Important symbols/config: `_sysprof_controlfd_instrument_new()` and final type declaration.
- Dependencies/integration: subclasses internal `SysprofInstrument`.
- Risks/study notes: fully private, reflecting that control-FD protocol is internal machinery rather than stable API.
