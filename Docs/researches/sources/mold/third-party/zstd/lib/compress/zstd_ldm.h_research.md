# Research: sources/mold/third-party/zstd/lib/compress/zstd_ldm.h

Source group: `group-007438-6fafc94016c0`
Grouped report: `Docs/researches/groups/group-007438-6fafc94016c0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_ldm.h`
- Purpose: Internal API for long-distance matching.
- Important symbols/config:
  - `ZSTD_LDM_DEFAULT_WINDOW_LOG`.
  - Declares table filling, sequence generation, block compression, skipping helpers, sizing helpers, and parameter adjustment.
  - Documents key usage constraints: caller must update the window first; sequence storage must be large enough; `ZSTD_ldm_blockCompress()` does not error.
- Dependencies: Includes `zstd_compress_internal.h` for LDM structs/types and `../zstd.h` for public CCtx-facing types.
- Integration role: Boundary between LDM implementation and the rest of the compressor pipeline.
- Risks:
  - API contracts are stateful and easy to violate, especially mixing `ZSTD_ldm_skipSequences()` and `ZSTD_ldm_skipRawSeqStoreBytes()`.
  - Header comment says `Ensures that the minMatchLength >= targetLength during optimal parsing`, but that enforcement is not visible here; worth validating in other code.
- Study notes: Treat this as the authoritative contract for sequencing LDM operations around block processing.
