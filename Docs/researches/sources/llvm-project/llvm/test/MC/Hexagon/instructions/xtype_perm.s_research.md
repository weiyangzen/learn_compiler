# Research: sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_perm.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/instructions/xtype_perm.s`
Exercises XTYPE/PERM encodings for saturation, pack/unpack, shuffle, splice, splat, sign/zero extend, and CABAC decode. Key mnemonics include `sat*`, `swiz`, `valignb`, `vspliceb`, `vrndwh`, `vsath*`, `shuffe/o*`, `vsplat*`, `vsxt*`, `vtrun*`, and `vzxt*`; it depends on packet-aware Hexagon MC parsing and integrates as permutation/pathological-dataflow coverage. Risk is confusing packed-result widths; study by separating scalar saturation, vector pack/saturate, shuffle/splice, and extend/truncate groups.
