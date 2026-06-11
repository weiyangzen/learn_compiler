# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/variadic-errors.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelCombinerEmitter/variadic-errors.td`
Purpose: negative tests for `GIVariadic` rules: must be last, cannot define outputs, must have consistent bounds, unique names, and only appear on variadic instructions, not patfrags. Integration role is enforcing parser/type invariants around variadic packs; risks are accepting ambiguous operand packing or reporting conflicts too late.
