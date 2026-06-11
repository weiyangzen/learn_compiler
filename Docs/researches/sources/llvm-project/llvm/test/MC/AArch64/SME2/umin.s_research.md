# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/umin.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umin.s`
- Purpose: positive MC test matrix for unsigned minimum on grouped vectors.
- Important symbols/config: standard SME2 assemble/disassemble/round-trip harness.
- Visible instruction space: same structural families as `umax.s`: `.h/.s/.d/.b`, 2-register and 4-register grouped operands, single restricted vector third operand, and grouped third-operand forms.
- Dependencies/integration: covers parser, encoder/decoder, and canonical printing for the `umin` opcode family.
- Risks: repetitive matrix means strong coverage but higher brittleness; changes in canonical list formatting would cascade.
- Study notes: the operand model is identical to `umax`; the encoded bytes differ in the opcode field, making these two files useful paired references.
