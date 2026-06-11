# Research: sources/lttng-tools/src/vendor/msgpack/object.h

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/object.h`
- Purpose: defines dynamically typed MessagePack object model used by pack/unpack and higher-level consumers.
- Important symbols/config: `msgpack_object_type`, container structs (`msgpack_object_array`, `msgpack_object_map`), scalar/string/bin/ext wrappers, `msgpack_object_union`, `msgpack_object`, `msgpack_object_kv`, and APIs `msgpack_object_print`, `msgpack_object_print_buffer`, `msgpack_object_equal`.
- Dependencies/integration/risk: depends on `zone.h` and `FILE`; this is central ABI-facing layout for decoded data. Risks are union-based interpretation and representation split between positive/negative integer types rather than a single numeric variant.
