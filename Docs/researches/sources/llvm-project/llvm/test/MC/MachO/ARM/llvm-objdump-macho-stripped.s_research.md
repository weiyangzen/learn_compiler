# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/llvm-objdump-macho-stripped.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/llvm-objdump-macho-stripped.s`
Purpose: checks that `llvm-objdump -d --macho` still disassembles stripped Thumb Mach-O objects with no symbols. The single `nop` is enough to verify raw decoding at offset 0. Integration role: tool-side usability regression coverage.
