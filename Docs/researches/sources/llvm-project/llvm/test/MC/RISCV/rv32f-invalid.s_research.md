# Research: sources/llvm-project/llvm/test/MC/RISCV/rv32f-invalid.s

Source group: `group-006937-701c540c9987`
Grouped report: `Docs/researches/groups/group-006937-701c540c9987_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rv32f-invalid.s`
Negative RV32F test covering offset range checks, malformed memory syntax, bad register classes, invalid rounding-mode placement, invalid rounding-mode mnemonics, and misuse of `D` instructions on `F`-only targets. It is broad parser/semantic coverage for single-precision FP; the most brittle checks are the exact extension-requirement strings and RM diagnostic wording.
