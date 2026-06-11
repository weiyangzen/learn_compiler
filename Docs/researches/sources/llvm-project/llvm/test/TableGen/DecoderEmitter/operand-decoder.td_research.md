# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/operand-decoder.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/operand-decoder.td`
Purpose: detailed regression for operand reconstruction paths in the disassembler. `I` defines operands with zero/nonzero initializers and one or two variable slices, and `CHECK`s verify the generated `tmp` accumulation. Role: documents how TableGen builds immediates from split fields while preserving initializer bits. Risk/study note: this is effectively the decoder analogue of bitfield lowering semantics.
