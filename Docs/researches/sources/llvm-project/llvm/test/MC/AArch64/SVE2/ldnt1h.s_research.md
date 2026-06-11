# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1h.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/ldnt1h.s`
Purpose: positive coverage for `ldnt1h` in shorthand and braced forms, targeting `.s` and `.d` destinations and optional scalar offsets. Integration role is encode/decode regression protection for the non-temporal halfword-load family. Study note: this mirrors `ldnt1b.s` structurally, letting you compare how element-width bits move across the opcode.
