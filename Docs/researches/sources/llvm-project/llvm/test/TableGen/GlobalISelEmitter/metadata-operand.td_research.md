# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/metadata-operand.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/metadata-operand.td`
Purpose: checks that metadata operands matched via `srcvalue` do not get LLT/type checks while pointer and value operands still do. Important symbols are `int_tgt_metadata_intrinsic`, `metadata_intrin_pat`, and `LOAD`; risk is treating metadata as a typed machine value and generating invalid operand checks.
