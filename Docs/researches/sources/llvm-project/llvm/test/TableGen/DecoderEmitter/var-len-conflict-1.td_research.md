# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/var-len-conflict-1.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/var-len-conflict-1.td`
Purpose: tests priority heuristics for variable-length decoder conflicts between 1-byte and 2-byte patterns. `I8_0/I8_1` and `I16_0..2` overlap if the decoder reads too far too early. Role: ensures the table first discriminates short encodings before touching later bytes. Risk/study note: this is about safe lookahead in variable-length decode.
