# Research: sources/mold/third-party/zstd/lib/decompress/zstd_decompress_block.c

Source group: `group-007440-7f9be2283ffe`
Grouped report: `Docs/researches/groups/group-007440-7f9be2283ffe_research.md`

## `sources/mold/third-party/zstd/lib/decompress/zstd_decompress_block.c`
- Purpose: decodes compressed blocks after frame/block headers are already validated. It handles literals decoding, FSE table reconstruction, sequence decoding, match/literal execution, overlap-safe copies, and decoder variant dispatch.
- Important symbols: `ZSTD_getcBlockSize()` parses 3-byte block headers; `ZSTD_decodeLiteralsBlock()` parses literal encodings (`set_basic`, `set_rle`, `set_compressed`, `set_repeat`); `ZSTD_buildFSETable()` / `ZSTD_buildSeqTable()` reconstruct sequence decode tables; `ZSTD_decodeSequence()` decodes one `(litLen, matchLen, offset)` triple; `ZSTD_execSequence*()` materialize matches/literals into output; `ZSTD_decompressBlock_internal()` ties the whole block pipeline together.
- Performance/CPU specialization: has runtime BMI2 dispatch (`DYNAMIC_BMI2`), short vs long sequence decoders, explicit prefetch-based long-offset path, alignment asm for x86_64 hot loops, and careful `wildcopy`/overlap helpers. This file is highly micro-optimized and ABI-sensitive in its assumptions about table layouts and buffer slack.
- Dependencies/integration: consumes `ZSTD_DCtx` fields defined in `zstd_decompress_internal.h` (entropy tables, repcodes, prefix/extdict pointers, literal buffers). Uses FSE/HUF/bitstream helpers from common headers and is invoked from both one-shot and streaming paths in `zstd_decompress.c`.
- Risks/edge cases: correctness relies on exact bounds around split literal buffers, extDict/prefix transitions, long-offset decoding on 32-bit, and wildcopy overread allowances. Many helpers intentionally permit limited overread/overwrite within reserved slack; misuse outside documented invariants would be dangerous. Offset/repcodes logic is subtle, especially repeat-offset handling when `litLength == 0`.
- Study notes: understand the block phases in order: literals -> sequence headers/tables -> sequence loop -> last literals. For behavior, compare `ZSTD_execSequence()` vs `ZSTD_execSequenceEnd()` and the split-literal variants; for performance, inspect the dispatch in `ZSTD_decompressBlock_internal()` that chooses prefetch vs standard decoders.
