# Research: sources/llvm-project/llvm/test/MC/MachO/debug_frame.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/debug_frame.s`
Purpose: verifies `.cfi_startproc/.cfi_endproc` can form an empty file-level frame and that `__debug_frame` gets only text relocations, not a relocation for the CIE pointer. Important symbol `_f` produces one FDE in `__DWARF,__debug_frame`. Risk: DWARF frame emission code often regresses on empty or file-scope CFI edge cases.
