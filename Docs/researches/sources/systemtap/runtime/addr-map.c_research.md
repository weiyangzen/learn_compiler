# Research: sources/systemtap/runtime/addr-map.c

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/addr-map.c`
Dispatcher wrapper that includes the platform-specific `addr-map.c` implementation for kernel or dyninst runtime. Its purpose is build-time selection rather than logic; study note: actual address validation behavior lives entirely in backend-specific files.
