# Research: sources/sysprof/src/libsysprof/sysprof-cpu-info.c

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-cpu-info.c`
- Purpose: simple GObject model for CPU metadata.
- Important symbols/config: construct-only properties `id`, `core-id`, `model-name`; private setters notify on mutation.
- Dependencies/integration: used by higher-level CPU discovery/presentation code not shown here.
- Risks/study notes: minimal logic; ABI is mainly property names and getter behavior.
