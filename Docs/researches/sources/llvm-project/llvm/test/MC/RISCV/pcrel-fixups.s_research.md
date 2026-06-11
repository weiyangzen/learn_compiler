# Research: sources/llvm-project/llvm/test/MC/RISCV/pcrel-fixups.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/pcrel-fixups.s`
Tests when `%pcrel_hi/%pcrel_lo` fixups can be fully resolved at assembly time. Important dimensions are same-fragment vs cross-fragment placement, local vs global/weak/ifunc symbol binding, and how enabling relax forces relocations to remain even when the value is locally knowable; this is a good study file for fixup folding policy.
