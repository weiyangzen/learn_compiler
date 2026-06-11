# Research: sources/mold/third-party/zstd/lib/compress/zstd_compress_internal.h

Source group: `group-007437-3c022dcad6f0`
Grouped report: `Docs/researches/groups/group-007437-3c022dcad6f0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_compress_internal.h`
- Purpose: central private header for `lib/compress`; defines the compressor’s core state, sequence representation, entropy table containers, window/history logic, hashing helpers, block/literal helpers, and internal entry points used across block compressors and streaming code.
- Important symbols/configuration: `SeqDef`, `SeqStore_t`, `ZSTD_getSequenceLength()`, `ZSTD_CCtx_params_s`, `ZSTD_CCtx_s`, `ZSTD_MatchState_t`, `ZSTD_window_t`, `ZSTD_dictMode_e`, `ZSTD_selectBlockCompressor()`, `ZSTD_LLcode()`, `ZSTD_MLcode()`, repcode/offbase macros, rolling-hash helpers, workspace-size macros, and overflow/window-management helpers like `ZSTD_window_enforceMaxDist()` / `ZSTD_window_correctOverflow()`.
- Dependencies: pulls in shared internals from `../common/zstd_internal.h`, bit utilities, `zstd_cwksp.h`, optional multithread support, and presplit/block-splitting support; many inline helpers rely on `MEM_*`, `BIT_*`, `HUF_*`, `FSE_*`, and debug/error macros defined elsewhere.
- Integration role: this is the contract that makes the compression submodules composable; fast/double-fast matchfinders emit `SeqStore_t`, literals/sequences encoders consume those buffers and entropy tables, and `ZSTD_CCtx` aggregates streaming, dictionary, workspace, and block-state ownership.
- Risks: long-length encoding supports only one oversized literal or match per `SeqStore_t`; many helpers assume prevalidated params and bounded indices; pointer/index overflow handling is subtle and correctness depends on maintaining cycle bits and dictionary invalidation rules.
- Study notes: read this file first to understand data flow: input window -> matchfinder emits `SeqDef` + literals -> code tables/entropy metadata -> block writer. The window/dictionary helpers explain most of the edge cases seen in fast and superblock paths.
