# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/SDNodeXForm-timm.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/SDNodeXForm-timm.td`
Purpose: tests `SDNodeXForm<timm>` import through `GICustomOperandRenderer` for intrinsic immediate operands, including side-effecting and value-returning intrinsic forms. Important symbols are `shiftl_1`, `gi_shiftl_1`, `SLEEP`, and `FOO`; risk is losing the imm-only requirement or failing to route the operand through the custom renderer.
