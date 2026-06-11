# Research: sources/lttng-tools/src/vendor/msgpack/pack_template.h

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/pack_template.h`
- Purpose: core wire-encoding implementation for MessagePack packing, instantiated through macros from `pack.h`.
- Important symbols/config: endian-sensitive `TAKE8_*` macros, integer encoding macros `msgpack_pack_real_*`, inline packers for numeric types, strings/bin/ext, container headers, and timestamp ext encoding logic in `msgpack_pack_timestamp`.
- Dependencies/integration/risk: depends on `_msgpack_store{16,32,64}` from `sysdep.h` and `MSGPACK_ENDIAN_*` from `lttng-config.h`; this is binary-format-critical code. Main risks are macro complexity, architecture-specific float/double handling, and any mismatch between compile-time type-size assumptions and actual platform ABI.
