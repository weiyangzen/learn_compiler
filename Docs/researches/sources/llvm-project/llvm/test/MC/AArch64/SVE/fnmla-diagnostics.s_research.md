# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmla-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmla-diagnostics.s`
Purpose: negative parser coverage for `fnmla`. Important checks: invalid predicate, invalid width mismatch, and illegal element-index syntax. Integration role: keeps `fnmla` operand rules aligned with the other predicated FMA-family instructions. Risks/study notes: mostly a parallel test to `fnmad-diagnostics.s`; inconsistency across these files usually signals parser-rule drift.
