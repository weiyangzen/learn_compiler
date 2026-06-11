# Research: sources/lttng-modules/include/counter/config.h

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/lttng-modules/include/counter/config.h`
- Purpose: configuration ABI for LTTng counters.
- Key symbols/config: `enum lib_counter_config_alloc`, `enum lib_counter_config_sync`, `struct lib_counter_config` with `alloc`, `sync`, arithmetic mode, and `counter_size`.
- Dependencies/integration: included by counter APIs/types; encodes allocation topology and width for runtime counter operations.
- Risks/study notes: arithmetic `SATURATE` is marked `TODO`, so visible API exposes a mode that may not be fully implemented elsewhere.
