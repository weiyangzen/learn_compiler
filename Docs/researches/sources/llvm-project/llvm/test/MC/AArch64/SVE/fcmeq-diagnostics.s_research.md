# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmeq-diagnostics.s

Source group: `group-006729-e2b75bbcf662`
Grouped report: `Docs/researches/groups/group-006729-e2b75bbcf662_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcmeq-diagnostics.s`
Negative test for `fcmeq`, rejecting `.b` predicate results and requiring the only valid FP literal to be `#0.0`; it also checks movprfx restrictions for both immediate and register forms. This documents the scalar-zero special case in floating compare parsing.
