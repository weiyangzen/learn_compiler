# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlt.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlt.s`
Purpose: positive encode/decode coverage for `saddlt` over legal widening pairs. Integration role is regression coverage for top-half signed add-long. Study note: byte comparisons with `saddlb.s` isolate the top/bottom opcode distinction.
