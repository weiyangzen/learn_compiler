# Research: sources/sysprof/src/sysprof/sysprof-window.h

Source group: `group-007642-af96087edde0`
Grouped report: `Docs/researches/groups/group-007642-af96087edde0_research.md`

## `sources/sysprof/src/sysprof/sysprof-window.h`
- Purpose: public window API for creating/opening Sysprof capture windows.
- Important symbols/configuration: constructor `sysprof_window_new()`, open helpers for file and fd paths, getters for `SysprofDocument` and `SysprofSession`.
- Dependencies/integration: depends on Adwaita, libsysprof types, application/session/template types.
- Risks/study notes: API makes window creation available both from an already-loaded document and from lazy async open paths.
