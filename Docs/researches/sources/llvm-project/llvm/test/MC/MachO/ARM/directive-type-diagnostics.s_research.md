# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/directive-type-diagnostics.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/directive-type-diagnostics.s`
Purpose: Darwin ARM diagnostic for malformed `.type` syntax. The only check is that `.type symbol 32` produces the expected parser error and caret. Study note: this is generic directive validation under Mach-O, not an ARM encoding test.
