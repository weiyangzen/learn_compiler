# Research: sources/llvm-project/llvm/test/MC/ARM/mve-load-store.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-load-store.s`
Purpose: exhaustive MC regression for ARM MVE load/store parsing and encoding, covering `vldrb/vstrb`, `vldrh/vstrh`, `vldrw/vstrw`, `vldrd/vstrd`, scalar base+imm, writeback, post-index, SP forms, vector-offset forms (`[rN, qM]`, `uxtw` scales), vector-pointer forms (`[qN]`), predicated aliases after `vpste`, and accepted mnemonic aliases like `.8/.16/.32`, `.s/.u/.f`. Dependencies/integration: drives `llvm-mc` with and without `+mve` and locks both encodings and diagnostics; main risks are tight operand rules (immediate ranges/scales, base register class, Q register range for pointer forms, dest/offset or dest/pointer anti-aliasing) and duplicated/ordering-sensitive checks that are useful when studying ARM MVE addressing classes.
