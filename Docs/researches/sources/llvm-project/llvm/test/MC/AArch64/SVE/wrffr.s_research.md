# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/wrffr.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/wrffr.s`
Positive test for `wrffr p?.b`, with a notable gating distinction: it requires `sve` but not `sme`. Its integration role is feature-gate specificity plus encoding/unknown-disassembly coverage for a stateful SVE flag-register instruction.
