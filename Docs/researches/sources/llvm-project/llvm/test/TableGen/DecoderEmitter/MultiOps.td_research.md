# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/MultiOps.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/MultiOps.td`
Purpose: validates decoder rules for operands with `MIOperandInfo`. It distinguishes illegal cases (complex operand without custom decoder, or complex operand with both custom decoder and named sub-ops) from a valid case. Role: keeps decoder operand-lowering rules strict and diagnosable. Study note: the test is partly a crash regression.
