# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/fminnm-diagnostics.s

Source group: `group-006717-d96061788404`
Grouped report: `Docs/researches/groups/group-006717-d96061788404_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/fminnm-diagnostics.s`
Purpose: negative tests for SME2 `fminnm`.

Important symbols/configuration: same structure as other min/max diagnostics files; validates vector-list constraints, restricted scalar register range, and suffix/register-class mismatches.

Dependencies: `llvm-mc`, `FileCheck`, SME2.

Integration role: ensures the `nm` min variant inherits the same parsing restrictions as `fmin`.

Risks/study notes: this is another symmetry test; keeping `fmin`, `fminnm`, `fmax`, and `fmaxnm` aligned is likely intentional and regression-prone if definitions are duplicated.
