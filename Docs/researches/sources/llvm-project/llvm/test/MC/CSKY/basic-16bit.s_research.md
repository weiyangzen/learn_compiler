# Research: sources/llvm-project/llvm/test/MC/CSKY/basic-16bit.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/CSKY/basic-16bit.s`
Purpose: large coverage of 16-bit CSKY instructions plus operand validation. Important content spans arithmetic, bit-test, loads/stores, branches, `lrw16`, and many `ERR` checks for immediate ranges, bad registers, bad operand counts, and unknown mnemonics; integration is core CK801/CK802 compressed ISA encoding/diagnostics, with high regression surface in operand constraints.
