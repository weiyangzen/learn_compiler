# Research: sources/llvm-project/llvm/test/MC/X86/disassemble-zeroes.s

Source group: `group-006983-39f8604b52ff`
Grouped report: `Docs/researches/groups/group-006983-39f8604b52ff_research.md`

## `sources/llvm-project/llvm/test/MC/X86/disassemble-zeroes.s`
Purpose: verify `llvm-objdump`’s default behavior for skipping large zero blocks and the `-z/--disassemble-zeroes` override. Important symbols/config: `.long 0`, repeated `.quad 0`, labels `main/foo/bar`, and dual `NODISASM` vs `DISASM` expectations. Integration role: covers disassembler presentation logic on object sections, not assembler semantics; risk/study note: useful study file for zero-suppression rules around labels and non-zero separators.
