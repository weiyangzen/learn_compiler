# Research: sources/llvm-project/llvm/test/MC/Mips/macro-li.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-li.s`
- Purpose: scalar `li` macro expansion test for integer immediates on 32-bit and 64-bit triples.
- Key config: same checks across mips32r2/r6 and mips64r2/r6.
- Important symbols: `addiu`, `ori`, `lui`, plus unary bitwise complement cases like `~0x80000001`.
- Integration role: baseline immediate-materialization coverage for assembler macros.
- Risks/study notes: boundaries around signed 16-bit vs upper-half-only constants are the core decision points; complement expressions prove the assembler folds unary operators before macro lowering.
