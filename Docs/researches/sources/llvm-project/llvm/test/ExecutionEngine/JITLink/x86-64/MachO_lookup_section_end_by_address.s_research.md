# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_lookup_section_end_by_address.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_lookup_section_end_by_address.s`
Purpose: regression test for relocations to anonymous section-end labels. `_R` stores `L__anon_end`, and `_main` loads `_R(%rip)`. Integration role: address lookup for anonymous end-of-section references in Mach-O. Risk: success-only.
