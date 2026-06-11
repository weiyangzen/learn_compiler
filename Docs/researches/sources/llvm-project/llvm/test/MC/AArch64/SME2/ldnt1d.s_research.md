# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/ldnt1d.s

Source group: `group-006718-d5869322afa6`
Grouped report: `Docs/researches/groups/group-006718-d5869322afa6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/ldnt1d.s`
This is the non-temporal `.d` grouped-load test, using `lsl #3` register offsets and `mul vl` immediates. It mirrors `ld1d.s` closely, so the main symbols worth noting are the non-temporal mnemonic and the preserved 2-register/4-register destination grouping rules. The duplication is deliberate and helps keep opcode selection separate from generic load parsing.
