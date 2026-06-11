# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabalb.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sabalb.s`
Purpose: positive encode/decode coverage for `sabalb` across `.b->h`, `.h->s`, and `.s->d`, including a legal plain `movprfx` case. Integration role is opcode regression coverage for bottom-half signed abs-diff accumulate long. Study note: this file is a good template for the many widen-accumulate families in SVE2.
