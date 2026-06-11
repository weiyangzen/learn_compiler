# Research: sources/llvm-project/llvm/test/MC/Mips/macro-aliases.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-aliases.s`
- Purpose/config/deps/integration: Positive alias test showing that `subu` with constant operands is rendered as `ADDiu` with the immediate sign inverted. It exercises both 3-operand and 2-operand spellings, positive/negative constants, and simple expressions on `$4`, `$gp`, and `$sp`.
- Risks/study notes: Checks are on shown instruction fields (`ADDiu`, `Imm`) rather than full encodings, so this is a display/lowering regression test. It pairs naturally with the invalid-case file to define the accepted alias surface.
