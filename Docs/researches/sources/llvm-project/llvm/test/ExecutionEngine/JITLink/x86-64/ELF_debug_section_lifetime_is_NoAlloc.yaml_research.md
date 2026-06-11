# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_debug_section_lifetime_is_NoAlloc.yaml

Source group: `group-006710-9b439c24c2fa`
Grouped report: `Docs/researches/groups/group-006710-9b439c24c2fa_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/x86-64/ELF_debug_section_lifetime_is_NoAlloc.yaml`
Purpose: synthetic ELF with DWARF sections proving that non-`SHF_ALLOC` debug sections are assigned `NoAlloc` lifetime. The YAML includes `.debug_*`, `.eh_frame`, relocations from debug sections to text/debug peers, and checks consume JITLink debug logs. Integration role: memory-lifetime policy for debug-only sections. Risk: closely tied to debug logging and section-flag interpretation.
