# Research: sources/mold/third-party/zstd/lib/common/fse.h

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/fse.h`
- Purpose/role: main public-plus-static header for Finite State Entropy, exposing version/error APIs, table normalization and serialization functions, CTable/DTable sizing macros, and inlined symbol encode/decode state machines when `FSE_STATIC_LINKING_ONLY` is set. Critical internal types are `FSE_CState_t`, `FSE_DState_t`, `FSE_symbolCompressionTransform`, and `FSE_decode_t`.
- Risks/study notes: the header mixes public API declarations with large inline implementation blocks and compile-time constants that heavily constrain valid table logs and workspace sizing. Reverse bitstream order and static-allocation macros are the main concepts to lock down before reading concrete compressor/decompressor code.
