# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fcvt.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fcvt.s`
Positive encoding matrix for the unary FP8 conversion family and their `*lt` variants, using source/destination register extremes to exercise operand bitfields. Important config is `+sve2,+fp8` or `+sme2,+fp8`, plus round-trip checks and `<unknown>` output when the feature is absent. This integrates encoder/decoder coverage for several closely related opcodes; the risk is mostly opcode-field mixups between `f1/f2` and `bf1/bf2` variants.
