# Research: sources/llvm-project/llvm/test/MC/RISCV/macho-local-symbol.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/macho-local-symbol.s`
Mach-O-specific symbol naming regression. It verifies a local assembler label `Ltmp0` becomes the lowercase/local-form symbol `ltmp0` in disassembly, so its integration role is symbol-table/display behavior in the Apple Mach-O backend rather than instruction semantics.
