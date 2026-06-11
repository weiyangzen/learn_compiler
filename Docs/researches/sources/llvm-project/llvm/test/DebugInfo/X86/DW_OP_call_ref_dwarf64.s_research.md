# Research: sources/llvm-project/llvm/test/DebugInfo/X86/DW_OP_call_ref_dwarf64.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/DW_OP_call_ref_dwarf64.s`
- Purpose: X86 DWARF64 regression ensuring `DW_OP_call_ref` is parsed and verified correctly in a DWARF64 CU.
- Important symbols/config: manual `.debug_abbrev` and `.debug_info`; DWARF64 marker `0xffffffff`, 64-bit unit length, DWARF v5 CU, variable with `DW_AT_location` exprloc containing opcode `154` (`DW_OP_call_ref`) and 64-bit operand `0x1100223344`.
- Dependencies/integration: consumed by `llvm-dwarfdump -debug-info` and `-verify`.
- Risks/study notes: verifies that the expression is accepted, not flagged as invalid; operand-size handling is the core concern.
