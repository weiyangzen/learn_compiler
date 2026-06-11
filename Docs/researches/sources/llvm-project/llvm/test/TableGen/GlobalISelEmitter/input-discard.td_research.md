# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/input-discard.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/input-discard.td`
Purpose: verifies a discarded source-pattern input can still be expressed using `srcvalue` while the selected instruction synthesizes an `IMPLICIT_DEF` for the missing machine operand. Integration role is operand-position preservation when source DAG inputs are ignored; risk is dropping operands incorrectly or failing to materialize placeholder defs.
