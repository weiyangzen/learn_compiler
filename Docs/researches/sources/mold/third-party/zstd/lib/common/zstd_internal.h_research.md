# Research: sources/mold/third-party/zstd/lib/common/zstd_internal.h

Source group: `group-007436-9b9891c7eb32`
Grouped report: `Docs/researches/groups/group-007436-9b9891c7eb32_research.md`

## `sources/mold/third-party/zstd/lib/common/zstd_internal.h`
Purpose: central internal header shared across compression, decompression, and dictionary-building paths. It defines format constants, coding tables, hot inline copy helpers, and key internal declarations.

Important symbols/configuration:
- Pulls in most of zstd’s internal substrate: `compiler.h`, `cpu.h`, `mem.h`, `debug.h`, `error_private.h`, `../zstd.h`, `fse.h`, `huf.h`, `xxhash.h`, optional `zstd_trace.h`.
- Public/static-linking config toggles: `ZSTD_STATIC_LINKING_ONLY`, `FSE_STATIC_LINKING_ONLY`, `XXH_STATIC_LINKING_ONLY`.
- Shared format constants:
  - block/frame sizes, `ZSTD_REP_NUM`, `repStartValue`
  - entropy coding parameters such as `MaxML`, `MaxLL`, `MaxOff`, `MLFSELog`, `LLFSELog`, `OffFSELog`
  - default normalization tables `LL_defaultNorm`, `ML_defaultNorm`, `OF_defaultNorm`
- Hot inline memory helpers:
  - `ZSTD_copy8`, `ZSTD_copy16`
  - `ZSTD_wildcopy()` with explicit overlap mode contract
  - `ZSTD_limitCopy()`
- Workspace heuristics:
  - `ZSTD_WORKSPACETOOLARGE_FACTOR`
  - `ZSTD_WORKSPACETOOLARGE_MAXDURATION`
- Internal types/APIs:
  - `ZSTD_bufferMode_e`
  - `ZSTD_frameSizeInfo`
  - `blockProperties_t`
  - declarations for `ZSTD_invalidateRepCodes`, `ZSTD_getcBlockSize`, `ZSTD_decodeSeqHeaders`
  - `ZSTD_cpuSupportsBmi2()` runtime feature probe

Dependencies:
- Extensive reliance on architecture/compiler feature macros from included headers.
- SIMD branches for ARM NEON and x86 SSE2 in copy helpers.
- Error handling aliases `ZSTD_isError`, `FSE_isError`, `HUF_isError` map to `ERR_isError`.

Integration role:
- This is the main internal contract layer tying format definitions to both encoder and decoder implementations.
- Copy helpers and coding-table constants are performance-critical primitives used across the library.
- Runtime BMI2 detection supports dispatch decisions in compression code.

Risks:
- `ZSTD_wildcopy()` intentionally over-reads/writes up to `WILDCOPY_OVERLENGTH`; callers must satisfy buffer slack guarantees.
- Overlap rules are subtle; misuse can yield silent corruption.
- Many constants are protocol-sensitive; changing them breaks compatibility or invalidates compression tables.
- Arch-specific copy paths require correct include/macro environment.

Study notes:
- When learning zstd internals, this header is the map of shared invariants.
- Pay special attention to the copy helpers and normalization tables; they underpin both performance and bitstream structure.
- The comments around overlap and literal-buffer placement explain real decoder safety constraints.
