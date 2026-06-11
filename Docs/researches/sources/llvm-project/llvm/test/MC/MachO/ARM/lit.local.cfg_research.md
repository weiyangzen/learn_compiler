# Research: sources/llvm-project/llvm/test/MC/MachO/ARM/lit.local.cfg

Source group: `group-006918-8120d75fa46c`
Grouped report: `Docs/researches/groups/group-006918-8120d75fa46c_research.md`

## `sources/llvm-project/llvm/test/MC/MachO/ARM/lit.local.cfg`
Purpose: Lit target gate for ARM Mach-O MC tests. It disables the directory unless `ARM` is present in `config.root.targets`. Risk is only skipped coverage if target naming changes.
