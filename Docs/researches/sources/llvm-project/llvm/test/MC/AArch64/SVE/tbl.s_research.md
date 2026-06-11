# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/tbl.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/tbl.s`
Positive encode/decode file for `tbl` across all widths, in both implicit single-table and explicit `{ zN.* }` spellings. Its integration role is to lock alias normalization and encoding equivalence between those spellings, with exact bytes and no-SVE fallback included.
