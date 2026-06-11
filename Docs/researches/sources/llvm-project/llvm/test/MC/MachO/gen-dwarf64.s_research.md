# Research: sources/llvm-project/llvm/test/MC/MachO/gen-dwarf64.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/gen-dwarf64.s`
Purpose: verifies `-dwarf64` produces DWARF64-formatted `.debug_info`, `.debug_frame`, and `.debug_aranges` on x86_64 Darwin. `_foo` with a tiny CFI region is enough to populate all three sections. Integration role: guards 64-bit DWARF container support, not just 64-bit target support.
