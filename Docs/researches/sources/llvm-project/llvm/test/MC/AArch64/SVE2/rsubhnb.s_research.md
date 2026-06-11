# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/rsubhnb.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/rsubhnb.s`
Purpose: positive encoding coverage for `rsubhnb` on legal widened-source/narrowed-destination pairs. Standard SVE2/SME gating and unknown fallback apply. Integration role is opcode regression coverage for bottom-half rounding subtract narrow. Study note: the operand progression `h->b`, `s->h`, `d->s` again defines the family.
