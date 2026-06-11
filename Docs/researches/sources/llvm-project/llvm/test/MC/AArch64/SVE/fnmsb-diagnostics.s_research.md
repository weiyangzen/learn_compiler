# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmsb-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmsb-diagnostics.s`
Purpose: negative parser coverage for `fnmsb`. Important checks: restricted predicate range, invalid widths, and rejection of element-indexed operand syntax. Integration role: closes out the diagnostic matrix for the FMA-family negative/sign variants. Risks/study notes: because these files are nearly isomorphic, accidental copy/paste errors in diagnostics are a maintenance risk.
