# Research: sources/llvm-project/llvm/test/MC/RISCV/directive-variant_cc.s

Source group: `group-006935-560d68272178`
Grouped report: `Docs/researches/groups/group-006935-560d68272178_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/directive-variant_cc.s`
- Purpose: tests the `.variant_cc` directive’s symbol marking and error handling.
- Important symbols/config: under object output it checks symbol `Other` bits / `[VARIANT_CC]` on local, global, weak, alias, and undefined symbols; under assembly with `ERR=1` it checks missing-operand and extra-token diagnostics.
- Dependencies/integration: couples assembler directive parsing with ELF symbol metadata emission and symbol binding directives like `.global`, `.weak`, `.set`.
- Risks/study notes: useful for understanding ordering semantics: applying `.variant_cc` before or after binding directives still marks the symbol, but aliases created with `.set` do not inherit the flag in this test.
