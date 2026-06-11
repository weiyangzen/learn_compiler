# Research: sources/llvm-project/llvm/test/MC/MachO/AArch64/data-in-code.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/AArch64/data-in-code.s`
Tests Mach-O data-in-code table emission from `.data_region` / `.end_data_region` markers, including `jt32/jt16/jt8` region kinds. Integration role: assembly directives to Mach-O `DataInCode` metadata rather than codegen itself.
