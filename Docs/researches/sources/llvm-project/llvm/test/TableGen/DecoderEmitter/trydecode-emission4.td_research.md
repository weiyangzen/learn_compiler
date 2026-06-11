# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/trydecode-emission4.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/trydecode-emission4.td`
Purpose: large-instruction version of fallback decoding with bit positions above 255. `InstA` and `InstB` place distinguishing bits in `Inst{509-502}` of a 512-bit word. Role: validates encoding of `OPC_CheckField` / extraction operands for large start offsets while still supporting fallback scopes. Study note: this protects very wide ISA decoders.
