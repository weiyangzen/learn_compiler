# Research: sources/lttng-tools/src/vendor/msgpack/objectc.c

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/objectc.c`
- Purpose: implements object serialization, human-readable printing, buffer printing, and deep equality for `msgpack_object`.
- Important symbols/config: `msgpack_pack_object` recursively serializes by type; `msgpack_object_print` and `_print_buffer` render text forms; macro `MSGPACK_CHECKED_CALL` manages bounded string building; `msgpack_object_equal` recursively compares arrays/maps/content.
- Dependencies/integration/risk: depends on `pack.h`, C stdio/string/ctype, and integer format macros. Important integration point is recursive traversal of decoded objects. Risks include recursion depth, float equality using exact `==`, and buffer printing returning `0` on truncation/error rather than a richer status.
