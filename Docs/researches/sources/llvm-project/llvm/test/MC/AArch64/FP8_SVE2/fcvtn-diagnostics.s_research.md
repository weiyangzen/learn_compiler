# Research: sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fcvtn-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fcvtn-diagnostics.s`
Negative tests for narrowing FP8 pair-list instructions `fcvtn`, `fcvtnb`, `bfcvtn`, and `fcvtnt`. The critical symbols are the vector-list shape rules: exactly two consecutive SVE vectors, first register even, matching element types, and legal destination width. Integration role is operand-list validation rather than encoding; study note: the file distinguishes generic “invalid operand” from the more specific vector-list structural errors.
