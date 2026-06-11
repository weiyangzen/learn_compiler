# Research: sources/llvm-project/llvm/test/MC/MachO/addrsig.s

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/addrsig.s`
Purpose: checks Mach-O `.addrsig` support on arm64 and the contents of `__llvm_addrsig`. Important symbols are `g1`, `g3`, `local`, `.Llocal`, while `.Lunseen` and `unseen` should not create visible symbol-table entries. Study note: this is symbol liveness/address-significance metadata rather than executable codegen.
