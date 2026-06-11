# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/fscale-diagnostics.c

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/fscale-diagnostics.c`
Purpose: negative diagnostics for SME2 FP8 `fscale`, despite the misleading `.c` extension. Important failures include invalid single-vector vs list operands, mismatched element widths, and misaligned 2-vector/4-vector list ranges. Dependencies/integration: `llvm-mc -mattr=+sme2,+fp8`. Risks/study notes: content is assembly; extension should not be read as C semantics.
