# Research: sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-diff-reloc-assign.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/darwin-x86_64-diff-reloc-assign.s`
Purpose: regression for a subtraction relocation involving an assigned symbol `_base = .`. `.long (0x2000) + _start_ap_2 - _base` must emit the expected subtractor/unsigned pair and avoid crashing. Integration role: assigned-symbol participation in diff relocs is a subtle x86_64 Mach-O case.
