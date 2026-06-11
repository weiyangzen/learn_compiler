# Research: sources/lttng-ust/src/common/msgpack/msgpack.h

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/msgpack/msgpack.h`
- Hidden-visibility interface for the MsgPack writer implementation.
- Declares `struct lttng_msgpack_writer` and the full serialization surface, including save/restore of writer position.
- Integration is explicit buffer ownership by caller; the library only mutates pointers and nesting counters.
- Study note: there is no reader/decoder here, only encoding support.
