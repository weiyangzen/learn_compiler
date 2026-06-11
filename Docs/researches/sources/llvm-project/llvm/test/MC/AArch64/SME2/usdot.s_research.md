# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/usdot.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/usdot.s`
Extensive positive encoding test for `usdot`, covering `vgx2` and `vgx4`, unindexed and indexed-lane forms, and source operands as single lists or paired lists. Important symbols are the ZA slice selectors like `za.s[w8, 0, vgx2]`, grouped vector lists, and lane forms `z?.b[n]`; aliases without explicit `vgxN` are also verified to print canonically with `vgx2`/`vgx4`. It integrates encoder, parser, alias normalization, disassembler, and unknown-feature fallback. Main risk is the large alias surface: canonical printing must stay consistent across shorthand and explicit grouping syntax.
