# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2be-movt-encoding.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2be-movt-encoding.s`
Purpose: validates endian-dependent emitted bytes and fixup placement for `movt r9, :upper16:(_bar)`. Important relocation/fixup kind is `fixup_t2_movt_hi16`. Integration role is relocation ABI correctness for big-endian Thumb object emission.
