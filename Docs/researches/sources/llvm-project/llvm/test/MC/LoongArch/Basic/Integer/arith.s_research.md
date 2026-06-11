# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/arith.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Integer/arith.s`
Core LoongArch integer arithmetic/logic encoding suite, with shared LA32/LA64 coverage plus an `.ifdef LA64` block for 64-bit-only ops. Important symbols span `add/sub/addi`, `alsl*`, `lu12i/lu32i/lu52i`, set-less-than, PC-relative materializers, bitwise ops, multiply/divide/mod families; it integrates as foundational opcode coverage. Risk is breadth and target-conditional complexity; study common ops first, then the LA64 block.
