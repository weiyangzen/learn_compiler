# Research: sources/llvm-project/llvm/test/DebugInfo/X86/DW_OP_call_ref_unexpected.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/DW_OP_call_ref_unexpected.s`
- Purpose: negative test ensuring `DW_OP_call_ref` is not interpreted in a location list entry.
- Important symbols/config: `.debug_loc` entry contains opcode `0x9a` plus a 32-bit operand; dummy `.debug_info` CU exists only to provide address size.
- Dependencies/integration: `llvm-dwarfdump -debug-loc` should print a decoding error for the bytes.
- Risks/study notes: useful boundary between DWARF expression contexts; same opcode is valid in exprloc but not here.
