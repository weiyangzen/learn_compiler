# Research: sources/lttng-tools/src/vendor/msgpack/zone.h

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/zone.h`
- Purpose: public memory-zone API and inline fast-path allocator used by the unpacker and possibly callers managing msgpack object lifetimes.
- Important symbols/config: `msgpack_zone`, chunk/finalizer structs, `MSGPACK_ZONE_CHUNK_SIZE`, alignment macro `MSGPACK_ZONE_ALIGN`, inline `msgpack_zone_malloc`, `msgpack_zone_malloc_no_align`, `msgpack_zone_push_finalizer`, and `msgpack_zone_swap`.
- Dependencies/integration/risk: depends on `sysdep.h`; this is the ownership backbone for decoded composite objects and finalizers. Risks are alignment-sensitive pointer arithmetic and the need for callers to understand that zones own memory en masse rather than per-object.
