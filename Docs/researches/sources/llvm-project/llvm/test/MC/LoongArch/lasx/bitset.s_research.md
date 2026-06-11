# Research: sources/llvm-project/llvm/test/MC/LoongArch/lasx/bitset.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lasx/bitset.s`
Purpose: covers register and immediate LASX bit-set instructions `xvbitset.*` and `xvbitseti.*` across widths. Role: regression for mnemonic/encoding mapping and width-sensitive immediate parsing. Study note: together with `bitclr.s` and `bitrev.s`, it exercises a coherent bit-manipulation subfamily.
