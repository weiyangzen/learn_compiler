# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2h-diagnostics.s

Source group: `group-006732-226cf6b15eaa`
Grouped report: `Docs/researches/groups/group-006732-226cf6b15eaa_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/ld2h-diagnostics.s`
Negative test for `ld2h` validation. It encodes the expected `mul vl` multiple-of-2 range, `p0..p7` predicate restriction, exactly two sequential `.h` registers, and scalar+scalar addressing with required `lsl #1`; this is effectively operand-spec documentation in test form.
