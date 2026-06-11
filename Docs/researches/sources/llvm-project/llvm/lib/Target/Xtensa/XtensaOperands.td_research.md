# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaOperands.td

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaOperands.td`
- Defines immediate, memory, and symbolic operand classes plus parsers/encoders/decoders.
- Important symbols:
  - Immediate classes like `imm8`, `imm12`, `imm12m`, `uimm4`, `uimm5`, `shimm1_31`, `entry_imm12`, branch-specific `b4const`/`b4constu`.
  - Memory operands `mem8`, `mem16`, `mem32`, `mem32n` with `MIOperandInfo = (ops AR, offset)`.
  - Address patterns `addr_ish1/2/4` mapping to selector helpers.
  - Symbolic operands `pcrel32call`, `brtarget`, `jumptarget`, `ltarget`, `L32Rtarget`.
- Dependencies: encoder/decoder/parser/print methods are implemented elsewhere in MC/asm parser code; address complex patterns depend on `XtensaISelDAGToDAG`.
- Integration role: operand contract layer joining TableGen instruction definitions to parser, disassembler, and isel address matching.
- Risks: predicate tables for `b4const`/`b4constu` are bespoke and easy to get wrong; memory offsets are constrained by access width/alignment and directly shape legal addressing.
- Study notes: when an instruction encoding seems odd, inspect the operand’s encoder/decoder and immediate predicate here first.
