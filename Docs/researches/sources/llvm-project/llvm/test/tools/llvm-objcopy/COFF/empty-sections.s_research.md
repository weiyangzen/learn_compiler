# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/empty-sections.s

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/empty-sections.s`
Purpose: regression test for `llvm-objcopy` fixing out-of-bounds `PointerToRawData` on empty COFF sections after section removal. Important symbols/configuration: builds an object with empty `.data` and `.bss`, removes `.bss`, then checks `.data` raw-data pointer becomes `0`. Dependencies/integration: depends on MC-produced nonzero raw pointer for empty sections and on `llvm-readobj --sections` output. Risks/study notes: this is about file-structure validity, not contents.
