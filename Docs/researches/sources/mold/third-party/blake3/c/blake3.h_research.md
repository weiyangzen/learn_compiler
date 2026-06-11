# Research: sources/mold/third-party/blake3/c/blake3.h

Source group: `group-007383-0def464b9802`
Grouped report: `Docs/researches/groups/group-007383-0def464b9802_research.md`

## `sources/mold/third-party/blake3/c/blake3.h`
- Purpose and role: public C ABI header for the standalone library, exporting constants, visibility macros, struct layouts, and hasher lifecycle functions.
- Important symbols and configuration: version/size macros (`BLAKE3_VERSION_STRING`, `BLAKE3_KEY_LEN`, `BLAKE3_OUT_LEN`, `BLAKE3_BLOCK_LEN`, `BLAKE3_CHUNK_LEN`, `BLAKE3_MAX_DEPTH`); export controls via `BLAKE3_API`/`BLAKE3_PRIVATE`; public structs `blake3_chunk_state` and `blake3_hasher`; API entry points for init, keyed mode, derive-key mode, update, finalize, seek-finalize, reset, and optional `blake3_hasher_update_tbb`.
- Risks and study notes: struct layout is part of the ABI because callers stack-allocate `blake3_hasher`; comments explain why `cv_stack` is `MAX_DEPTH + 1`, which is a direct consequence of lazy merging in `blake3.c`; header/implementation version macros must stay synchronized.
