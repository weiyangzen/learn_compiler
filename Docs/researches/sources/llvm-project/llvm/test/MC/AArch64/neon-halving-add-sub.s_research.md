# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-halving-add-sub.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-halving-add-sub.s`
Purpose: covers integer halving add/subtract families `shadd/uhadd/shsub/uhsub` for byte/halfword/word vectors in 64-bit and 128-bit arrangements. Important symbols are signed-vs-unsigned opcode twins and the recurring arrangement matrix; config only requires `+neon`. Integration role is broad opcode-table coverage for classic integer NEON arithmetic; risk is no `.2d` forms because the instruction family does not use them here, so this file alone should not be generalized to all vector widths. Study note: the top opcode nybble changes systematically between add/sub and signed/unsigned variants.
