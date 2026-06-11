# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/lit.local.cfg

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/lit.local.cfg`
Purpose: lit gating for the X86 MCA test directory. If `"X86"` is absent from `config.root.targets`, the whole subtree is marked unsupported. Integration role: test-suite configuration rather than MCA logic.
