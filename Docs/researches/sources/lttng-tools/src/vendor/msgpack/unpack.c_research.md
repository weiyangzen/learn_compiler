# Research: sources/lttng-tools/src/vendor/msgpack/unpack.c

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/unpack.c`
- Purpose: implements object construction callbacks, streaming unpacker lifecycle/buffer management, zone ownership handling, and one-shot unpack APIs.
- Important symbols/config: `unpack_user`, `template_callback_*` family, reference-count helpers over the unpack buffer, `msgpack_unpacker_*` APIs, and inclusion of `unpack_template.h` for the state machine.
- Dependencies/integration/risk: depends on `unpack.h`, `unpack_define.h`, `util.h`, atomics, and `msgpack_zone`; this is the main runtime glue from parser bytes to `msgpack_object`. Risks center on buffer/zone lifetime when objects reference input memory, stack-limited nesting delegated to the template, and complex ownership transitions in `flush_zone`/buffer expansion.
