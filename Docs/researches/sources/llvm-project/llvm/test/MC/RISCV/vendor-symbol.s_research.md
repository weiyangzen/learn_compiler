# Research: sources/llvm-project/llvm/test/MC/RISCV/vendor-symbol.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/vendor-symbol.s`
Purpose: ensures vendor relocation marker symbols do not collide with user-defined assembly symbols of the same names. Important symbols/config: `.option exact`, Qualcomm `qc.e.bgeui`, Andes `nds.bbc/bbs`, relocations `R_RISCV_VENDOR`, `R_RISCV_QC_E_BRANCH`, `R_RISCV_NDS_BRANCH_10`, and symbol-table expectations showing local ABS vendor identifiers plus separate global code labels. Dependencies/integration: tests assembler symbol handling and vendor relocation plumbing; risk/study note: subtle namespace/sema regression test.
