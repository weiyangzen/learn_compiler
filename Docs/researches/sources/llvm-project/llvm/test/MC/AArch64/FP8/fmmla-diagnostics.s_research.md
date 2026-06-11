# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/fmmla-diagnostics.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/fmmla-diagnostics.s`
Purpose: negative diagnostics for FP8 matrix multiply-accumulate `fmmla`. Important failures include wrong accumulator widths, invalid vector qualifiers, wrong source element types, and accidental fallback to `f16mm` requirements. Dependencies/integration: `llvm-mc -mattr=+f8f16mm,+f8f32mm`. Risks/study notes: shows that FP8 MM and FP16 MM are distinct feature gates even with similar mnemonic shape.
