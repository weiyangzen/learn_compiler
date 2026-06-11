# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/sadalp.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/sadalp.s`
Purpose: positive coverage for `sadalp` on `.b->h`, `.h->s`, and `.s->d`, plus legal predicated and plain `movprfx` cases. Integration role is opcode and MOVPRFX compatibility regression coverage for signed pairwise add-accumulate long. Study note: this is one of the few files where the prefix compatibility depends on matching the destination element size, as highlighted by the diagnostics companion.
