# Research: sources/systemtap/includes/stap-probe.h

Source group: `group-007650-3d5581bbace3`
Grouped report: `Docs/researches/groups/group-007650-3d5581bbace3_research.md`

## `sources/systemtap/includes/stap-probe.h`
Purpose: thin wrapper exposing `PROBE`, `PROBE1`...`PROBE10` macros that either expand to SystemTap SDT probes or disappear at compile time. Key configuration is `ENABLE_SDT_PROBES`; dependency is `config.h` plus `sys/sdt.h`. Integration role: lets project code instrument itself without directly depending on the larger macro API. Risk: when SDT probes are disabled these become empty statements, so code must not rely on side effects in macro arguments.
