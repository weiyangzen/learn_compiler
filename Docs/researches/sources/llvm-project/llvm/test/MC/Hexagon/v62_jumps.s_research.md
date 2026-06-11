# Research: sources/llvm-project/llvm/test/MC/Hexagon/v62_jumps.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/v62_jumps.s`
Regression that a compound packet is split into legal single instructions when needed on v62. The packet mixes `cmp.eq`, `p0.new` jump, and `r0=r1 ; jump`, and checks final emitted order/encoding; it integrates as packet-compounding legality coverage. Risk is subtle scheduling/packetization dependence.
