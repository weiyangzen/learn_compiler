# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/bfdot.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/bfdot.s`
Positive BF16 coverage for `bfdot z?.s, z?.h, z?.h` and indexed `z?.h[lane]` forms with legal lanes `0` and `3`, plus legal unpredicated movprfx combinations. Study note: comparing plain and indexed encodings here reveals the lane field placement and restricted source-register class behavior.
