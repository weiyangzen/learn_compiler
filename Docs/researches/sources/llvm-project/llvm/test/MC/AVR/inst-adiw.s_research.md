# Research: sources/llvm-project/llvm/test/MC/AVR/inst-adiw.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-adiw.s`
Purpose: tests `adiw` encoding, immediate edge values, allowed register pairs, and relocation emission via `R_AVR_6_ADIW`. Important operands include `r24`, `r26`, `r28`, `r30`, symbolic `SYMBOL`, and even `r25` as a relocatable expression target. Risk: combines instruction semantics with relocation plumbing, so failures may come from either layer.
