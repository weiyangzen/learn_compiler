# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/bfdot-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfdot-diagnostics.s`
Negative BF16 test for `bfdot`, covering destination/source width legality, restricted `z0.h..z7.h` lane-source bank, indexed form lane bounds `[0,3]`, invalid indexed register classes, and predicated movprfx hazards. This file is important because indexed BF16 dot-product operands have unusual register-bank restrictions.
