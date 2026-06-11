# Research: sources/lttng-modules/src/lib/msgpack/msgpack.c

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/src/lib/msgpack/msgpack.c`
Purpose: self-contained MessagePack writer used in kernel and non-kernel contexts. Important symbols: low-level append/encode helpers plus public `lttng_msgpack_begin_*`, `write_*`, save/restore position, and writer init/fini APIs; strings, arrays, maps, signed/unsigned ints, booleans, and nil are supported using fix* and 16/64-bit encodings as needed. Dependencies/integration: kernel path uses `lttng/probe-user.h` for safe user-memory reads and Linux byteorder helpers; non-kernel path swaps in libc/endian support. Risks/study notes: functions generally return `-1` rather than errno, float constants are defined but no float writer is visible here, and `lttng_msgpack_write_user_str()` intentionally mirrors ring-buffer truncation semantics around faulting user strings.
