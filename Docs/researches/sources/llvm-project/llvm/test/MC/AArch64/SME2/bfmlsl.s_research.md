# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmlsl.s

Source group: `group-006716-f59079acc70d`
Grouped report: `Docs/researches/groups/group-006716-f59079acc70d_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/bfmlsl.s`
Positive MC coverage for `bfmlsl` under `+sme2`, mirroring `bfmlal.s` but for the subtract-long form. It exercises non-indexed, indexed, grouped (`vgx2`/`vgx4`), and grouped-list-to-grouped-list operand forms, with alias normalization checked through `CHECK-INST`. Dependencies are the standard LLVM MC pipeline and SME2 gating. Study note: this file is useful for spotting the opcode-bit deltas between `bfmlal` and `bfmlsl`, because operand matrices are intentionally parallel.
