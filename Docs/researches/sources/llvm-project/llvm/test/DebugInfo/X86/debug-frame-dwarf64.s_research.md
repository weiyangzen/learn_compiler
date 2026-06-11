# Research: sources/llvm-project/llvm/test/DebugInfo/X86/debug-frame-dwarf64.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/debug-frame-dwarf64.s`
Purpose: positive coverage for DWARF64 `.debug_frame` parsing of both a CIE and an FDE. Symbols `.LCIE`/`.LFDE` encode the 64-bit unit marker, 64-bit length fields, CIE ID `0xffffffffffffffff`, standard CFA parameters, and an FDE that references the CIE by section-relative pointer. Dependencies are MC section layout and dwarfdump frame decoding. Study note: this is the canonical “good” counterpart to the previous negative test.
