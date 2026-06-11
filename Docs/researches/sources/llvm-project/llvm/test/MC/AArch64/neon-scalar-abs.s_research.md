# Research: sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-abs.s

Source group: `group-006753-1611c6cd49de`
Grouped report: `Docs/researches/groups/group-006753-1611c6cd49de_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/neon-scalar-abs.s`
Purpose: scalar NEON test for integer `abs`, FP absolute difference `fabd`, and saturating absolute `sqabs`. Important config is `+neon,+fullfp16` because `fabd h` is present; dependencies are scalar AdvSIMD syntax rather than general integer core instructions. Integration role is scalar opcode coverage for operations that also exist in vector forms elsewhere; risk is limited register sampling. Study note: this file shows how scalar AdvSIMD mnemonics reuse vector family names but encode in the `5e/7e` scalar space.
