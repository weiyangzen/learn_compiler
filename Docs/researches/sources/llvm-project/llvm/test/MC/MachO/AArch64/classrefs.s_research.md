# Research: sources/llvm-project/llvm/test/MC/MachO/AArch64/classrefs.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/classrefs.s`
Relocation test ensuring a reference in `__objc_classrefs` can produce an external `ARM64_RELOC_UNSIGNED` against a local label symbol (`Lbar`). Important for Mach-O symbol/relocation handling in ObjC data sections.
