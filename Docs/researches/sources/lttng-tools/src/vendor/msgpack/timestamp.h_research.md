# Research: sources/lttng-tools/src/vendor/msgpack/timestamp.h

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/timestamp.h`
- Purpose: defines msgpack timestamp representation and conversion from `msgpack_object` ext objects.
- Important symbols/config: `msgpack_timestamp { int64_t tv_sec; uint32_t tv_nsec; }` and inline `msgpack_object_to_timestamp()` decoding ext type `-1` with sizes 4, 8, or 12.
- Dependencies/integration/risk: uses `_msgpack_load32/64` and `msgpack_object` layout; integration role is MessagePack timestamp ext decoding. Risk is strict dependence on ext type/size conventions and no validation beyond those fields.
