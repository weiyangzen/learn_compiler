# Research: sources/lttng-tools/src/vendor/msgpack/unpack.h

Source group: `group-007343-8ece0a7fd478`
Grouped report: `Docs/researches/groups/group-007343-8ece0a7fd478_research.md`

## `sources/lttng-tools/src/vendor/msgpack/unpack.h`
- Purpose: public deserializer API for one-shot and streaming MessagePack decoding.
- Important symbols/config: `msgpack_unpacked`, `msgpack_unpack_return`, `msgpack_unpacker` struct layout, initialization/destruction APIs, buffer reservation helpers, result-zone helpers, and inline accessors like `msgpack_unpacker_message_size()` / `parsed_size()`.
- Dependencies/integration/risk: depends on `zone.h` and `object.h`; callers interact directly with internal buffer pointers, so correct reserve/fill/consumed sequencing is required. The struct layout is also part of the practical ABI for C callers.
