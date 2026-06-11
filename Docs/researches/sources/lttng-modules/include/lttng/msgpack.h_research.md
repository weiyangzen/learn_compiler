# Research: sources/lttng-modules/include/lttng/msgpack.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/msgpack.h`
Small serialization API for writing Msgpack into a caller-supplied buffer. The writer tracks bounds and nesting for arrays and maps.
Important symbols are `lttng_msgpack_writer`, the scalar/string/map/array emitters, and save/restore position helpers for backpatch-style workflows. It has minimal dependencies (`linux/types.h` or `stdint.h`). Study note: the ABI is intentionally low-level and buffer-oriented; correctness depends on callers respecting nesting and size limits, which are not enforced here beyond function return codes.
