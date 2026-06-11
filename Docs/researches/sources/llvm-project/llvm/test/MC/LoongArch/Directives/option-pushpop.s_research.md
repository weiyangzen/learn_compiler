# Research: sources/llvm-project/llvm/test/MC/LoongArch/Directives/option-pushpop.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Directives/option-pushpop.s`
Tests `.option push/pop` state stacking for relax/norelax and verifies corresponding relocation emission. Important integration points are `la.pcrel` expansion to `pcalau12i` + `addi.d` and conditional presence of `R_LARCH_RELAX`; study note is that `pop` must restore the full prior feature state, not just the last toggled bit. Risk is relocation-order brittleness.
