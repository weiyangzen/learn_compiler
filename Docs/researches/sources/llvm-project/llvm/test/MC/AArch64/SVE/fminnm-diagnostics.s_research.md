# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fminnm-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fminnm-diagnostics.s`
- Diagnostic test for `fminnm`, matching the rule set of `fmin` but for the non-NaN-propagating form.
- Rejects invalid immediates, tied-operand mismatches, bad widths, and invalid predicates.
- Risk area is consistency with `fmaxnm`; both files encode the shared immediate-domain constraint.
