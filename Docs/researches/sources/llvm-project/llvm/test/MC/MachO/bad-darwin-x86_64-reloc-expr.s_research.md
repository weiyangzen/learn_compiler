# Research: sources/llvm-project/llvm/test/MC/MachO/bad-darwin-x86_64-reloc-expr.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/bad-darwin-x86_64-reloc-expr.s`
Purpose: parser-side rejection of a non-relocatable arithmetic expression in a relocation context. `.quad (0x1234 + (4 * SOME_VALUE))` must fail with `expected relocatable expression`. Integration role: guards MCExpr validation before Mach-O lowering.
