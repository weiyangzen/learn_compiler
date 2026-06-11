# Research: sources/llvm-project/llvm/test/MC/Mips/memory-offsets.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/memory-offsets.s`
- Purpose: parser test for memory operand expressions accepted by `parseMemOperand`.
- Key config: MIPS32 assembly with arithmetic, bitwise, logical, shift, modulo, and symbol-containing expressions inside offsets.
- Important symbols: `__start`, `.ent/.end`, many `lw $31, ...($29)` cases, and final expression requiring `%hi/%lo` split relocation.
- Integration role: validates constant-folding and expression parsing in load/store operands, including when offset exceeds 16 bits and needs address materialization.
- Risks/study notes: logical `||` is intentionally exercised and folds to `1`; the last case proves symbol+constant expressions can trigger multi-instruction lowering.
