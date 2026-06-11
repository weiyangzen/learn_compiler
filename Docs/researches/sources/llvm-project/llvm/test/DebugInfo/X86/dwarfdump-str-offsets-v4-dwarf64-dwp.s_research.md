# Research: sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-v4-dwarf64-dwp.s

Source group: `group-006708-dc9fdb0b0d87`
Grouped report: `Docs/researches/groups/group-006708-dc9fdb0b0d87_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/dwarfdump-str-offsets-v4-dwarf64-dwp.s`
Purpose: DWP/package variant of the previous scenario, with one DWARF32 CU and one DWARF64 CU sharing a `.debug_str_offsets.dwo` section whose contributions therefore use different entry widths. `.debug_cu_index` supplies the per-unit offsets and sizes. Dependencies are package index routing plus mixed-width contribution dumping. Risk: if entry size is inferred globally instead of per-contribution, one of the two CUs will decode incorrectly.
