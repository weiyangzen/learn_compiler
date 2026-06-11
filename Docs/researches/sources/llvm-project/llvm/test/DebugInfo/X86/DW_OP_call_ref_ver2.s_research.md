# Research: sources/llvm-project/llvm/test/DebugInfo/X86/DW_OP_call_ref_ver2.s

Source group: `group-006707-449b44b17afc`
Grouped report: `Docs/researches/groups/group-006707-449b44b17afc_research.md`

## `sources/llvm-project/llvm/test/DebugInfo/X86/DW_OP_call_ref_ver2.s`
- Purpose: regression for operand-size parsing of `DW_OP_call_ref` when the CU version is 2.
- Important symbols/config: DWARF v2 CU, block-form location containing `DW_OP_call_ref` plus a 32-bit operand `0x11223344`; comment explains old code incorrectly tied operand size to address size for version 2.
- Dependencies/integration: `llvm-dwarfdump` should still show `DW_OP_call_ref 0x11223344`.
- Risks/study notes: the test intentionally uses an opcode introduced after DWARF2 to verify parser robustness rather than strict spec conformance.
