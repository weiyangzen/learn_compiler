# Research: sources/llvm-project/llvm/test/MC/Mips/msa/test_bit.s

Source group: `group-006928-25304bc82d8c`
Grouped report: `Docs/researches/groups/group-006928-25304bc82d8c_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/msa/test_bit.s`
- Purpose/coverage: encoding checks for immediate bit-manipulation MSA instructions such as `bclri`, `binsli`, `binsri`, `bnegi`, `bseti`, `sat_*`, `slli`, `srai/srari`, and `srli/srlri`.
- Notes: Pairs naturally with `test_i5.s`/`test_i8.s` because it emphasizes element-width-specific immediate packing. Good study file for understanding how bit-position/immediate ranges scale by lane width.
