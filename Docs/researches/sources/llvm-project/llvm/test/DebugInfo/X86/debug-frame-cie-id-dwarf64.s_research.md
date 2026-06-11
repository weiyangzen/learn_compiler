# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debug-frame-cie-id-dwarf64.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-frame-cie-id-dwarf64.s`
Purpose: regression for DWARF64 `.debug_frame` parsing where an FDE with CIE pointer `0xffffffff` must not be misclassified as a CIE just because that value resembles a DWARF32 CIE ID. Important layout is DWARF64 mark, length, FDE CIE pointer, initial location, and range; expected result is failure to resolve a CIE. Dependency is `llvm-dwarfdump -debug-frame` row decoding. Risk: frame parsing bugs here can silently corrupt unwind/debug interpretation.
