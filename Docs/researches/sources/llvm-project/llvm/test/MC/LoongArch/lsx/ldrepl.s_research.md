# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/ldrepl.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ldrepl.s`
Verifies replicate-load instructions `vldrepl.{b,h,w,d}` with scaled immediate offsets and ABI GPR names. Study value: the offset scaling differs by element width, matching the diagnostics in `invalid-imm.s`.
