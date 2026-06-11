# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-lzcnt.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Barcelona/resources-lzcnt.s`
Baseline resource table for `lzcntw/l/q` in register and memory forms. Register forms are 1-uOp, 3-cycle Port1 ops; folded-memory forms are 2-uOp, 8-cycle ops with added `SBPort23` pressure, making this the clean cost reference that complements the partial-register hazard tests.
