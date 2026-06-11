# Research: sources/lttng-tools/src/common/index/index.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/index/index.cpp`
- Purpose: creates, opens, reads, writes, and refs index files backed by trace chunks and `fs_handle`.
- Important symbols/config: `_lttng_index_file_create_from_trace_chunk`, read-only/write constructors, `lttng_index_file_write/read/get/put`, and `lttng_index_file_release`. Creation optionally unlinks an existing file to preserve live-reader semantics during rotation.
- Dependencies/integration/risks: depends on trace chunk APIs, file-handle abstraction, and CTF index layout. Integration role is persistent packet indexing for trace streams. Study note: write mode initializes and writes a header immediately; read mode validates magic/version/record length before accepting the file.
