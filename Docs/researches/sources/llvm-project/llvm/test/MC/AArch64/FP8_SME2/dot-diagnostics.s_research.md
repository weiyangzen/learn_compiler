# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/dot-diagnostics.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/dot-diagnostics.s`
Purpose: extensive negative diagnostics for SME FP8 dot-product instructions on ZA tiles. Important mnemonics are `fdot`, `fvdot`, `fvdotb`, and `fvdott`; errors cover bad ZA suffixes, illegal `w8`-`w11` selector registers, invalid vector-select ranges, wrong vector grouping counts, restricted source register ranges, and lane index bounds. Dependencies/integration: `llvm-mc -mattr=+sme-f8f16,+sme-f8f32`. Risks/study notes: this file documents the complicated ZA slice syntax better than the positive file.
