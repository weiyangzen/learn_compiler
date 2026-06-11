# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/trn1-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/trn1-diagnostics.s`
Negative coverage for `trn1` on both data and predicate registers, checking bad vector kind qualifiers, width mismatches, missing operands, out-of-range register numbers/classes, and `movprfx` incompatibility for vector forms. This is a good study file for instructions that have parallel `z` and `p` register encodings but no predication operand.
