# Research: sources/llvm-project/llvm/test/MC/LoongArch/lsx/ffint.s

Source group: `group-006917-cca969e988af`
Grouped report: `Docs/researches/groups/group-006917-cca969e988af_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/lsx/ffint.s`
Covers integer-to-float conversions and split-lane variants: `vffint.*`, `vffintl.d.w`, `vffinth.d.w`, plus one 3-operand `vffint.s.l`. Important because this mixes unary and ternary encodings inside one instruction family.
