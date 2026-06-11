# Research: sources/sysprof/src/libsysprof/sysprof-document-ctrset.c

Source group: `group-007634-b7217a683049`
Grouped report: `Docs/researches/groups/group-007634-b7217a683049_research.md`

## `sources/sysprof/src/libsysprof/sysprof-document-ctrset.c`
Frame wrapper for packed counter-value sets, counting populated ids across groups of eight and returning raw 8-byte values plus counter id. It deliberately leaves endianness/type interpretation to later layers; bounds checks stop on truncated groups, but `get_raw_value()` assumes the caller already validated `nth`.
