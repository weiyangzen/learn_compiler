# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqadd-diagnostics.s

Source group: `group-006738-995b22cd1d5b`
Grouped report: `Docs/researches/groups/group-006738-995b22cd1d5b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sqadd-diagnostics.s`
Negative MC file for predicated saturating add, focusing on destructive-form invariants: destination must equal the first source, element widths must match, and predicate must be a restricted merging predicate. It integrates with the parser’s operand-consistency checks rather than deep encoding logic.
