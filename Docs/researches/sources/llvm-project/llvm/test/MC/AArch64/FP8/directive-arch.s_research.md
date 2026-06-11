# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8/directive-arch.s

Source group: `group-006711-69bc08f613b3`
Grouped report: `Docs/researches/groups/group-006711-69bc08f613b3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8/directive-arch.s`
Purpose: positive counterpart to the previous file. Important configuration enables each FP8-related feature via `.arch`, emits a representative instruction, then disables it again. Dependencies/integration: `llvm-mc` textual assembly output. Risks/study notes: useful as a feature-to-instruction map for the FP8 family.
