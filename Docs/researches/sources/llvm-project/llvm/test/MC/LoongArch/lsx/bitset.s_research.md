# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/bitset.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/bitset.s`
Covers LSX bit-set instructions across element widths and immediate/register forms: `vbitset{,i}.{b,h,w,d}`. Important symbols are the per-width immediates and expected encodings; study note: this file is useful for spotting opcode-family layout differences between register and immediate encodings.
