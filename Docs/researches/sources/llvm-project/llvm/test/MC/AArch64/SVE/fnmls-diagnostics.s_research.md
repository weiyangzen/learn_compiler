# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmls-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmls-diagnostics.s`
Purpose: negative validation for `fnmls`. Important checks mirror the FMA-family pattern: restricted predicate, width mismatch, and invalid indexed operand. Integration role: ensures consistent diagnostics for another sign/operation combination in the fused FP group. Risks/study notes: high duplication means broad parser refactors can require synchronized edits across several sibling files.
