# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/sub-arg-dag-error-1.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/sub-arg-dag-error-1.td`
Purpose: crash-regression/diagnostic test for named sub-args on an operand that has no sub-operands. The failing pattern is `(RC $r):$op`. Role: ensures the decoder reports a clear arity mismatch instead of crashing.
