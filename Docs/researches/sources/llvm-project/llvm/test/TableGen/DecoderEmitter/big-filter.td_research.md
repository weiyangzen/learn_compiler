# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/big-filter.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/big-filter.td`
Purpose: regression for 128-bit decoder filters containing a full 64-bit all-ones case. `I1` and `I2` differ in low 64 bits and bit 127. Role: ensures large switch/filter constants are serialized correctly into the decoder table. Risk/study note: this targets table encoding edge cases, not instruction semantics.
