# Research: sources/lttng-modules/include/wrapper/random.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/random.h`
Declaration-only wrapper for boot ID retrieval, exposing `wrapper_get_bootid()` and `BOOT_ID_LEN`. It depends on clock definitions for UUID string size.
Its role is support for default trace-clock UUID generation. Implementation is not shown.
