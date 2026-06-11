# Research: sources/lttng-tools/src/vendor/msgpack/unpack_define.h

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/unpack_define.h`
- Purpose: shared enums and constants for the unpack state machine template.
- Important symbols/config: `MSGPACK_EMBED_STACK_SIZE` default 32, `msgpack_unpack_state` values for header/trailing-byte parser states, and `msgpack_container_type` for array/map assembly.
- Dependencies/integration/risk: consumed by `unpack.c` and `unpack_template.h`; this fixes parser stack depth and state numbering, so changes directly affect parsing behavior and overflow limits.
