# Research: sources/mold/third-party/zstd/lib/compress/zstd_opt.h

Source group: `group-007438-6fafc94016c0`
Grouped report: `Docs/researches/groups/group-007438-6fafc94016c0_research.md`

## `sources/mold/third-party/zstd/lib/compress/zstd_opt.h`
- Purpose: Internal declarations for optimal-parsing compressors and tree update helper.
- Important symbols/config:
  - Declares `ZSTD_updateTree()` for dictionary loading/table prep.
  - Declares `btopt`, `btultra`, `btultra2`, plus dictMatchState/extDict variants where supported.
  - Provides `ZSTD_COMPRESSBLOCK_*` macro aliases or `NULL` when excluded.
- Dependencies: Includes `zstd_compress_internal.h`.
- Integration role: Strategy-selection header for the high-compression parser family.
- Risks:
  - Variant availability is build-dependent; callers must handle excluded strategies correctly.
  - Commented limitation that `btultra2` lacks extDict/dictMatchState support is part of the API contract.
- Study notes: Small header, but useful for mapping which optimal variants exist and which are intentionally unsupported.
