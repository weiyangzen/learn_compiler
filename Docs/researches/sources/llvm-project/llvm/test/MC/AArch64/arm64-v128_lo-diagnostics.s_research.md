# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-v128_lo-diagnostics.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-v128_lo-diagnostics.s`
- Purpose: negative test for invalid vector-lane operands involving high register numbers in scalar-by-element multiply instructions.
- Important symbols/config: all three instructions are expected to fail under `-mattr=neon`, each with `error: invalid operand for instruction`.
- Dependencies: NEON operand validation for element forms and shape compatibility between vector/scalar destinations and lane sources.
- Integration role: ensures the assembler rejects malformed lane-operand combinations rather than silently reinterpreting them.
- Risks: diagnostics are generic, so the exact rejected condition is not documented by the test.
- Study notes: the file name suggests `v128_lo`/lane constraints; the visible assertions only prove rejection, not which structural rule caused it.
