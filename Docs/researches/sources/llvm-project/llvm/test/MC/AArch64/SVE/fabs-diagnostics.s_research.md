# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fabs-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fabs-diagnostics.s`
Negative test for predicated `fabs`, checking restricted predicate range and disallowing `.b` or mismatched widths. Its main role is to pin operand-class checks for unary FP predicated operations.
