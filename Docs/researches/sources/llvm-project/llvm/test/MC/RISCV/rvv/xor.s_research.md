# Research: sources/llvm-project/llvm/test/MC/RISCV/rvv/xor.s

Source group: `group-006939-3b571b0d8e4b`
Grouped report: `Docs/researches/groups/group-006939-3b571b0d8e4b_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/rvv/xor.s`
Purpose: tests vector XOR in `vv`, `vx`, `vi` forms plus the `vnot.v` alias/pseudo. Important symbols are the final two cases where `vnot.v` assembles to the same encoding class as `vxor.vi ... -1` but prints as `vnot.v`. Integration role: covers boolean ALU behavior and a user-facing alias within the same family. Study note: compare with `aliases.s`; there `vnot` is contrasted against canonical no-alias output, while here it is treated as normal accepted syntax.
