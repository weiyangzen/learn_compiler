# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fsqrt-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fsqrt-diagnostics.s`
Purpose: negative parser checks for predicated `fsqrt`. Important checks reject `.b`, reject `/z` without newer ISA, and enforce restricted predicates. Integration role: unary FP sqrt validator. Risks/study notes: same structure as the `frint*` diagnostics, so shared parser changes can fan out here.
