# Research: sources/llvm-project/llvm/test/MC/ARM/vpush-vpop.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/vpush-vpop.s`
Purpose: checks ARM and Thumb encodings for `vpush`/`vpop` on `d` and `s` register lists, and that optional size suffixes are ignored in canonical printing. Integration role is multi-register VFP stack operation coverage across both instruction sets. Risk: asm-printer normalization is asserted twice due to suffixed/unsuffixed duplicates.
