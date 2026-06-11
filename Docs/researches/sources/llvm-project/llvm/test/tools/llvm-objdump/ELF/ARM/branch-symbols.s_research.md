# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/branch-symbols.s

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/ELF/ARM/branch-symbols.s`
- Purpose: ARM/Thumb disassembly test for branch-target symbolization and relocation printing, covering direct branches, calls with immediate offsets, calls with relocations, low-overhead branch instructions, and CBZ/CBNZ. It exercises both `.arm` and `.thumb` modes in one file.
- Dependencies/integration/risk/study notes: Important symbols are `foo`, `bar`, `baz`; important relocations are `R_ARM_CALL`, `R_ARM_JUMP24`, and `R_ARM_THM_CALL`. Study note: the file explicitly documents a current limitation where relocated calls display self-referential branch targets because relocations are not folded into printed branch destinations.
