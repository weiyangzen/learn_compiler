# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-rand.s

Source group: `group-006747-ca5413b80601`
Grouped report: `Docs/researches/groups/group-006747-ca5413b80601_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.5a-rand.s`
Positive/gating test for `RNDR` and `RNDRRS`. It requires explicit `+rand` and shows that generic `+v8.5a` is insufficient, producing “expected readable system register” when absent. Study note: this distinguishes optional v8.5 extensions from mandatory baseline ones.
