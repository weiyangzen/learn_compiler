# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/VarLenDecoder.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/VarLenDecoder.td`
Purpose: tests variable-length instruction DAG encodings and decoder emission. Key pieces are memory operands with sub-ops, custom per-slice decoders, `FOO16`/`FOO32` variable-length `Inst` dags, and the generated `InstrLenTable`. Role: ensures decoder tables encode instruction length, can “make up” enough bits before checking/decoding, and reconstruct mixed decoded/custom-decoded operands correctly. Risk/study note: this is one of the more ABI-sensitive decoder tests here.
