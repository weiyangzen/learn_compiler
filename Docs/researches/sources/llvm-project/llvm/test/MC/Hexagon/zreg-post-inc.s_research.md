# Research: sources/llvm-project/llvm/test/MC/Hexagon/zreg-post-inc.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/zreg-post-inc.s`
Negative test for invalid new-value production when a predicated `z=vmem(r4++#0)` follows a predicated scalar `.new` store in the same packet. It integrates as a special-case packet/new-value legality check involving the `z` register and post-increment load. Risk is low, but it documents that `z` loads are not valid producers for that consumer.
