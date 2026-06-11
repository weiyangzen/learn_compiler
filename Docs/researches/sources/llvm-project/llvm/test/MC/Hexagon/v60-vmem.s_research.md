# Research: sources/llvm-project/llvm/test/MC/Hexagon/v60-vmem.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-vmem.s`
Large HVX vector memory test covering post-increment, base+offset, `m0/m1`, `:nt`, P/Q-predication, `.tmp/.cur`, and `.new` store consumers. Important symbols are `vmem`/`vmemu`, vector temporary/current destination forms, and many addressing modes; it integrates as the main HVX vector-memory syntax/encoding corpus. Risk is complexity of address-mode and destination-state combinations; study addressing mode families first, then `.tmp/.cur/.new` interactions.
