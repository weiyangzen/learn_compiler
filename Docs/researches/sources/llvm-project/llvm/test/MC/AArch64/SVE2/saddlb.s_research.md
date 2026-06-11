# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlb.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/saddlb.s`
Purpose: positive encode/decode coverage for `saddlb` over the legal widen pairs `.b->h`, `.h->s`, `.s->d`. Integration role is opcode regression coverage for bottom-half signed add-long. Study note: this is a canonical example of SVE2 “long” arithmetic family testing.
