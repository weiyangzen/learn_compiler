# Research: sources/sysprof/src/libsysprof/sysprof-energy-usage.c

Source group: `group-007635-8233c2edefb6`
Grouped report: `Docs/researches/groups/group-007635-8233c2edefb6_research.md`

## `sources/sysprof/src/libsysprof/sysprof-energy-usage.c`
- Purpose: tiny proxied instrument wrapper for RAPL/energy collection through sysprofd.
- Key symbols: `SysprofEnergyUsage` derives from `SysprofProxiedInstrument`; `sysprof_energy_usage_init()` sets `call_stop_first = TRUE`; constructor binds system bus name `org.gnome.Sysprof3` and object path `/org/gnome/Sysprof3/RAPL`.
- Dependencies/integration: depends on private proxied-instrument machinery to do actual D-Bus communication.
- Risks/study notes: nearly all behavior is inherited; correctness depends on remote object contract and stop-order semantics.
