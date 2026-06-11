# Research: sources/mold/third-party/zstd/lib/decompress/zstd_decompress_internal.h

Source group: `group-007440-7f9be2283ffe`
Grouped report: `Docs/researches/groups/group-007440-7f9be2283ffe_research.md`

## `sources/mold/third-party/zstd/lib/decompress/zstd_decompress_internal.h`
- Purpose: shared internal definitions for decompression modules. It defines decode tables, workspace sizes, stream/block stage enums, dictionary bookkeeping, literal buffer modes, and the full `ZSTD_DCtx_s` layout.
- Important symbols/configuration: base tables `LL_base`, `OF_base`, `OF_bits`, `ML_base`; `ZSTD_seqSymbol` and `ZSTD_seqSymbol_header`; workspace sizing macros like `ZSTD_BUILD_FSE_TABLE_WKSP_SIZE`; stream stages `ZSTD_dStage` and `ZSTD_dStreamStage`; dictionary modes `ZSTD_dictUses_e`; literal placement enum `ZSTD_litLocation_e`.
- `ZSTD_DCtx_s` role: central decompression state object carrying entropy tables, bitstream/output continuity info, frame params, checksum state, dictionary references (`ddict`, `ddictLocal`, `ddictSet`), buffered streaming buffers, literal scratch buffers, legacy support fields, and tracing/fuzzing hooks.
- Dependencies/integration: included by both decompression C files; imports constants and types from common headers and public zstd headers. The layout and sizing here directly constrain performance code in block decoding and lifecycle/reset code in frame decompression.
- Risks: this header embeds many low-level invariants: workspace aliasing expectations, extra literal slack for wildcopy, buffer sizes for HUF/FSE construction, and context fields that must stay synchronized across multiple state machines. Changes here are high-risk for memory layout, performance, and ABI compatibility inside the vendored zstd code.
- Study notes: treat this as the decompressor’s data model. Understanding `previousDstEnd`/`prefixStart`/`virtualStart`/`dictEnd`, plus `stage` vs `streamStage`, is essential before reading the .c files.
