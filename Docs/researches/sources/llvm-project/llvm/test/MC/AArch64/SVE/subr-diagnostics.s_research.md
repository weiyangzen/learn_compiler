# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/subr-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/subr-diagnostics.s`
Negative test for `subr`, structurally parallel to `sub-diagnostics.s` but for reverse subtract. It validates element kinds/widths, predication syntax, restricted predicates, tied destination operand, immediate domains, and predicated-`movprfx` hazard behavior; study note: this file shows that reverse arithmetic shares nearly all parser rules with forward arithmetic.
