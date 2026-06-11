# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r6/nal.s

Source group: `group-006926-089ece8e74c7`
Grouped report: `Docs/researches/groups/group-006926-089ece8e74c7_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r6/nal.s`
Object/disassembly regression for `nal` on both little- and big-endian `mips32r6`. It uses `llvm-mc -filetype=obj` piped into `llvm-objdump` and checks that both a preceding `bnezc` and the `nal` itself have a delay-slot `nop`, with comments calling out forbidden-slot behavior. This is more integration-heavy than most MC tests because it depends on object emission and objdump formatting, not just assembly-time encoding.
