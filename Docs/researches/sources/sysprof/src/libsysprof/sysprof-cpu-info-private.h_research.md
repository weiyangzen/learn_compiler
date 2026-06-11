# Research: sources/sysprof/src/libsysprof/sysprof-cpu-info-private.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-cpu-info-private.h`
- Purpose: private mutators for otherwise read-mostly CPU info objects.
- Important symbols/config: setters for `core_id` and `model_name`.
- Dependencies/integration: complements public `SysprofCpuInfo` getters.
- Risks/study notes: private setters imply instances may be initially constructed and then enriched later.
