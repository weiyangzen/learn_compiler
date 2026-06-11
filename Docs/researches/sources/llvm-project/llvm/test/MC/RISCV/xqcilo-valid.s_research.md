# Research: sources/llvm-project/llvm/test/MC/RISCV/xqcilo-valid.s

Source group: `group-006942-03e669afd1d6`
Grouped report: `Docs/researches/groups/group-006942-03e669afd1d6_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/xqcilo-valid.s`
Main positive coverage for `xqcilo`, validating extended 6-byte encodings across min/max/representative offsets for all byte/half/word load/store variants, both with and without `+zcb`. The second half proves when custom large-offset instructions collapse to standard or Zcb-compressed memory ops (`c.lw`, `c.sw`, `c.lbu`, `c.lhu`, `c.lh`, `c.sb`, `c.sh`, `c.lwsp`, `c.swsp`) if offsets are small enough. Integration role is encode/decode plus compression interaction coverage. Risk: this file is heavily alias-sensitive across two extension sets. Study note: it documents that `+zcb` unlocks extra byte/half compressed aliases beyond core compressed word forms.
