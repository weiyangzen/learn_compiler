# Research: sources/mold/third-party/zstd/lib/common/fse_decompress.c

Source group: `group-007435-b47df6c6fde3`
Grouped report: `Docs/researches/groups/group-007435-b47df6c6fde3_research.md`

## `sources/mold/third-party/zstd/lib/common/fse_decompress.c`
- Purpose/role: concrete FSE decompression implementation: builds decode tables from normalized counts and decodes compressed symbols through a two-state loop. Main units are `FSE_buildDTable_internal()`, `FSE_decompress_usingDTable_generic()`, and workspace-driven `FSE_decompress_wksp_bmi2()`.
- Risks/study notes: fast/slow decode selection hinges on `fastMode` in the DTable header, and correctness depends on careful `BIT_reloadDStream()` state transitions. Workspace layout is manual and size-checked; that makes this file important for ABI-adjacent memory sizing and corruption handling.
