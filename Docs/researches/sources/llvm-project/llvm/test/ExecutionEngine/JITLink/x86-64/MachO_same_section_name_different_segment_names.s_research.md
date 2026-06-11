# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_same_section_name_different_segment_names.s

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/MachO_same_section_name_different_segment_names.s`
Purpose: ensures Mach-O sections are keyed by full `(segment, section)` pair, not just section name. It defines `__TEXT,__const` and `__DATA,__const` simultaneously. Integration role: section identity correctness. Risk: success-only.
