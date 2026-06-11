# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/Flags.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/Flags.td`
Purpose: checks propagation of `GISelFlags`, specifically `GIIgnoreCopies`, from whole patterns and nested PatFrags into emitted matcher opcodes like `GIM_RecordInsnIgnoreCopies` and `GIM_CheckIsSameOperandIgnoreCopies`. Integration role is preserving copy-skipping semantics through nested match trees; risk is inheriting the flag too broadly or failing to clear it when a child PatFrag sets it back to zero.
