# Research: sources/llvm-project/llvm/test/MC/RISCV/xandesperf-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xandesperf-invalid.s`
Purpose: negative operand-range coverage for `+xandesperf` on RV32-style widths. Important symbols/config: bit-index immediates, 7-bit compare immediates, branch displacements, `bfos/bfoz` fields, GP-relative signed offsets with width/alignment constraints for byte/half/word variants. Dependencies/integration: parser and immediate-check coverage for Andes custom instruction formats; risk/study note: many operand classes are enumerated explicitly.
