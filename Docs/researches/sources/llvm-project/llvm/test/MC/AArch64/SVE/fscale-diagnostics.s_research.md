# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fscale-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fscale-diagnostics.s`
Purpose: negative coverage for predicated `fscale`. Important checks: destination/source tie requirement, invalid widths, and restricted predicate `p0..p7`. Integration role: validates operand semantics for a predicated FP scaling instruction whose first source is tied to destination. Risks/study notes: tied-operand diagnostics are the distinctive rule here.
