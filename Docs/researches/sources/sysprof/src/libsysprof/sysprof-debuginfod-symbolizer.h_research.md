# Research: sources/sysprof/src/libsysprof/sysprof-debuginfod-symbolizer.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-debuginfod-symbolizer.h`
- Purpose: public API for the optional debuginfod-backed symbolizer.
- Important symbols/config: `sysprof_debuginfod_symbolizer_new(GError **)` is availability-gated as `SYSPROF_AVAILABLE_IN_48`.
- Dependencies/integration: consumer must handle construction failure when debuginfod support is missing.
- Risks/study notes: runtime availability is not guaranteed even if the header is present.
