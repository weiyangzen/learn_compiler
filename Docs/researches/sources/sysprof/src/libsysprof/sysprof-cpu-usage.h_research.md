# Research: sources/sysprof/src/libsysprof/sysprof-cpu-usage.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-cpu-usage.h`
- Purpose: public constructor/type declaration for CPU-usage recording.
- Important symbols/config: `sysprof_cpu_usage_new()`.
- Dependencies/integration: another public `SysprofInstrument`.
- Risks/study notes: semantics depend on Linux runtime files, not encoded in the API contract here.
