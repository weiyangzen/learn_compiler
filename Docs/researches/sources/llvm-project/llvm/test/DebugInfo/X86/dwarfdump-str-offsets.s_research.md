# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets.s`
Purpose: main positive DWARFv5 string-offsets coverage for normal and split units. It combines two CUs, one TU, one split CU, one split TU, mixed contribution widths (DWARF32 and DWARF64), a deliberate gap, and many string-index form widths (`strx`, `strx1..4`) plus type references. Dependencies are section dumpers, unit attribute decoding, `.dwo` handling, and verifier behavior. Study note: this is the canonical reference fixture for how LLVM expects v5 string-offset contributions to look.
