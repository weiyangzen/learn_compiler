# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2p1/movaz-diagnostics.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2p1/movaz-diagnostics.s`
Large negative test suite for `movaz`, covering both tile-to-vector-list and tile-to-single-vector extraction forms. It validates complex immediate syntax like `w12, 0:1`/`0:3`, scalar immediate bounds by element width, selector register range `w12..w15`, matrix operand family constraints (`za?h`/`za?v` with matching element kinds), and rejection of `vgx` suffixes on tile-to-vector syntax. This is one of the most specification-heavy files in the set; risk is very high brittleness because the expected error messages are long and specialized.
