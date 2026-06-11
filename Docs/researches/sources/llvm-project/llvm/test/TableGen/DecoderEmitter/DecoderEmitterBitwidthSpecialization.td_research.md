# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/DecoderEmitterBitwidthSpecialization.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/DecoderEmitterBitwidthSpecialization.td`
Purpose: compares default decoder generation with `-specialize-decoders-per-bitwidth` and optional function-table dispatch. Important symbols are `Instruction8Bit`, `Instruction16Bit`, and `Inst0..3`, whose operand counts drive multiple decoder cases. Role: verifies table shape, per-bitwidth `DecodeIdx` numbering, specialized `decodeToMCInst` signatures, and the optional decode-function table. Risk/study note: this is backend-structure validation rather than decode semantics.
