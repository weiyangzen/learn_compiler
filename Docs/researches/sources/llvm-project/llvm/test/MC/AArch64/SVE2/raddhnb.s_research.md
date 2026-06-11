# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/raddhnb.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/raddhnb.s`
Purpose: positive encoding coverage for `raddhnb` across `h->b`, `s->h`, and `d->s` source/destination width pairs. Standard SVE2/SME gating and unknown fallback are used. Integration role is backend regression coverage for bottom-half rounding add-narrow. Study note: the three examples fully encode the allowed width ladder.
