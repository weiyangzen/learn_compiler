# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzfinx-aliases-valid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfinx-aliases-valid.s`
Purpose: checks alias behavior for `+zfinx`, where FP scalar ops use integer registers. Important symbols/config: `fmv/fabs/fneg`, compare aliases, CSR aliases (`frcsr/fscsr`, obsolete `frsr/fssr`, `frrm/fsrm/fsrmi`, `frflags/fsflags/fsflagsi`), and omitted-rounding aliases for FP ops. Dependencies/integration: spans instruction aliases plus CSR-name printing in assembler/disassembler; risk/study note: this file is important because it couples ISA extension enablement with otherwise base-ISA CSR aliases.
