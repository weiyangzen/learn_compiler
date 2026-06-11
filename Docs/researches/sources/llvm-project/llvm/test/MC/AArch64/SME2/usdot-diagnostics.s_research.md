# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/usdot-diagnostics.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/usdot-diagnostics.s`
Negative test for `usdot`, focused on ZA tile selector validation. It checks the restricted W-register window (`w8`..`w11`), tile offset range, lane-index range for indexed source forms, and restricted Z register range for indexed operands. This file integrates parser checks specific to SME tile addressing and indexed-lane dot-product forms rather than generic SVE lists alone. Study note: the diagnostics show the mnemonic supports both `vgx2` and `vgx4` groupings, each sharing the same W-register/tile-offset constraints.
