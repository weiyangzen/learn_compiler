# Research: sources/llvm-project/llvm/test/MC/Mips/mips3/invalid-mips5-wrong-error.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips3/invalid-mips5-wrong-error.s`
This is a known-bug tracker: the listed paired-single/MIPS5 instructions are correctly rejected on `mips3`, but the current diagnostic is `unknown instruction` rather than a feature-gating error. Its integration role is documentation-backed regression coverage for current behavior, not the ideal behavior; study note: if parser support improves, this file will need rewriting even if correctness stays the same.
