# Research: sources/sysprof/src/libsysprof/sysprof-cpu-info.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-cpu-info.h`
- Purpose: public read API for per-CPU metadata objects.
- Important symbols/config: getters for CPU ID, core ID, and model name.
- Dependencies/integration: public model type within libsysprof analysis/UI surfaces.
- Risks/study notes: no constructor is exposed here, reinforcing producer-controlled creation.
