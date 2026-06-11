# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/additional-encoding.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/additional-encoding.td`
Purpose: checks `AdditionalEncoding` support in the disassembler. `NOP` has one primary encoding and three additional encodings; `SHIFT0..3` share the same high-level opcode region but use nonzero payloads and a custom `ShAmtOp` decoder. Role: ensures additional encodings become extra decode-table cases without duplicating instruction semantics. Study note: `hasCompleteDecoder = false` on `ShAmtOp` keeps decode fallback behavior relevant.
