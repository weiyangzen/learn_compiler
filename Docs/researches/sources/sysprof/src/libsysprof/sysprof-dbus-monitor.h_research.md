# Research: sources/sysprof/src/libsysprof/sysprof-dbus-monitor.h

Source group: `group-007633-5c91ac14cdfc`
Grouped report: `Docs/researches/groups/group-007633-5c91ac14cdfc_research.md`

## `sources/sysprof/src/libsysprof/sysprof-dbus-monitor.h`
- Purpose: public API for creating D-Bus monitoring instruments by bus type or explicit address.
- Important symbols/config: constructors plus getters for `bus-type` and `bus-address`.
- Dependencies/integration: public `SysprofInstrument` subtype.
- Risks/study notes: only one of bus type or address is expected to drive recording semantics.
