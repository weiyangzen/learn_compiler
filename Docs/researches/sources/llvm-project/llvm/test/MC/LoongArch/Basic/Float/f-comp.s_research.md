# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/f-comp.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/f-comp.s`
Full single-precision FP compare matrix mirroring the D version. Important symbols are `fcmp.{caf,cun,ceq,...,sune}.s`, all targeting `$fcc0`; it integrates as mnemonic-table validation for F-extension compares. Risk is primarily repetition, but this is exactly the kind of table-driven area where coverage matters.
