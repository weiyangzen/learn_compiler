# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/InvalidEncoding.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/InvalidEncoding.td`
Purpose: negative tests for mismatches between declared instruction `Size` and actual `Inst`/`SoftFail` coverage. The three conditional cases cover extra nonzero bits past size and too-few bits specified for the size. Role: enforces encoding completeness/consistency in the decoder backend. Risk/study note: this protects binary-tooling correctness directly.
