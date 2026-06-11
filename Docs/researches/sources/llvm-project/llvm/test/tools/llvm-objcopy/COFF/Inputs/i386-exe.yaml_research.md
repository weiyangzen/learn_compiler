# Research: sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/Inputs/i386-exe.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objcopy/COFF/Inputs/i386-exe.yaml`
Purpose: synthetic 32-bit executable image with `.text`, `.data`, and `.reloc`. Important symbols/configuration: populated PE optional header, reloc directory pointing at `.reloc`, and no symbol table. Dependencies/integration: baseline executable input for COFF objcopy transformations that must preserve image semantics. Risks/study notes: relocation table presence means section removal/reordering could invalidate directory RVAs.
