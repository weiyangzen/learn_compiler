# Research: sources/lttng-ust/src/common/msgpack/msgpack.c

Source group: `group-007370-ce43764f8fbe`
Grouped report: `Docs/researches/groups/group-007370-ce43764f8fbe_research.md`

## `sources/lttng-ust/src/common/msgpack/msgpack.c`
- Implements a bounded MsgPack writer for metadata/capture payload serialization without dynamic allocation.
- Core writer state is `struct lttng_msgpack_writer`; key APIs encode maps, arrays, strings, blobs, integers, doubles, and nil/booleans while advancing `write_pos` inside a caller-provided buffer.
- The implementation carefully byteswaps numeric payloads to big-endian MsgPack format and supports both kernel and userspace builds via different includes/assert backends.
- Integration role is binary payload construction for tracing/event-notifier features. Risks: only lengths up to MsgPack `map16/array16/str16/bin32` are supported here, no automatic rollback on partial failure except explicit save/restore helpers, and nesting counters are debug assertions only.
