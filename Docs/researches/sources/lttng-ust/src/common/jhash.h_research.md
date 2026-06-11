# Research: sources/lttng-ust/src/common/jhash.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/jhash.h`
- Provides a variable-length byte-array hash (`jhash`) for strings and arbitrary binary keys, again derived from Jenkins lookup3.
- Core function is `hashlittle()`, with optimized branches for aligned little-endian 32-bit and 16-bit reads plus a byte-by-byte fallback.
- Notable implementation detail: the original fast tail path was deliberately removed in favor of a safer version that avoids out-of-bounds reads and is friendlier to Valgrind/ASan.
- Dependencies include endian macros from `lttng/ust-endian.h`. Study note: this is better suited than `hash.h` for event names and other variable-length identifiers.
