# Research: sources/sysprof/src/libsysprof/sysprof-energy-usage.h

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-energy-usage.h`
- Purpose: public type/constructor declaration for the energy-usage instrument.
- Key symbols: type macros and `sysprof_energy_usage_new()`.
- Dependencies/integration: returns `SysprofInstrument *`, so it plugs into generic instrument orchestration.
- Risks/study notes: header exposes no configuration surface; backend endpoint is fixed in the `.c` file.
