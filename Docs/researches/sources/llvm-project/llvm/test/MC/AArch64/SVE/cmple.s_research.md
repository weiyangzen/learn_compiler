# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/cmple.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/cmple.s`
Positive test for `cmple`; same-width register forms disassemble canonically as `cmpge` with swapped operands, while mixed-width-to-`.d` and immediate forms keep `cmple`. This file is important for alias policy, not just encoding correctness, so regressions could appear as textual disassembly changes even if binary encodings stay stable.
