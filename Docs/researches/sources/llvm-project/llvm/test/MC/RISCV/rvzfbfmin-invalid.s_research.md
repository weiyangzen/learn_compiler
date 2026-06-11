# Research: sources/llvm-project/llvm/test/MC/RISCV/rvzfbfmin-invalid.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvzfbfmin-invalid.s`
Purpose: negative parser/feature-gating coverage for `+zfbfmin,+d`. Important symbols/config: simm12 range checks for `flh/fsh`, malformed memory operands, invalid FP/GPR class usage for `fmv.x.h` and `fmv.h.x`, and explicit rejection of `zfhmin` conversion instructions (`fcvt.*.h`). Dependencies/integration: tests MC diagnostics and extension gating text; risk/study note: good operand validation, but no positive BF16 arithmetic here.
