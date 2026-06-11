# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmad-diagnostics.s

Source group: `group-006731-aa2e3efe2fb2`
Grouped report: `Docs/researches/groups/group-006731-aa2e3efe2fb2_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fnmad-diagnostics.s`
Purpose: negative validation for predicated fused negative multiply-add `fnmad`. Important cases: invalid restricted predicate, invalid widths (`.b`, mismatched `.s` vs `.h`), and rejection of indexed-lane syntax. Integration role: confirms parser shape for four-operand predicated FMA-family instructions. Risks/study notes: the “element index is not allowed” case distinguishes this instruction from lane forms like `fmul`.
