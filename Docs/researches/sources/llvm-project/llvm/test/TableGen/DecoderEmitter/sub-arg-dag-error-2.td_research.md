# Research: sources/llvm-project/llvm/test/TableGen/DecoderEmitter/sub-arg-dag-error-2.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/DecoderEmitter/sub-arg-dag-error-2.td`
Purpose: similar crash-regression for a custom operand with no declared sub-operands receiving a named sub-arg. The operand is `(CustomOp $i):$op`. Role: keeps sub-arg validation strict and safe.
