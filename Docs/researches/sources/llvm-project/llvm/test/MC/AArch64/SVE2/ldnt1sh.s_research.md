# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sh.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1sh.s`
Purpose: positive encode/decode tests for `ldnt1sh` in both accepted destination spellings, with `.s/.d` widening and optional `x0/xzr` offsets. Integration role is opcode and syntax regression coverage for sign-extending halfword loads. Study note: canonical disassembly again normalizes some offset spelling choices.
