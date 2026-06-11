# Research: sources/sysprof/src/libsysprof/sysprof-battery-charge.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-battery-charge.h`
- Purpose: public constructor/type declaration for the battery-charge instrument.
- Important symbols/config: classic GObject type macros plus `sysprof_battery_charge_new()`.
- Dependencies/integration: subclasses `SysprofInstrument`; installed as public API.
- Risks/study notes: header is thin; all semantics live in the recorder implementation.
