# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-move.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-move.s`
Tests FP move/select and LA64-only double register transfer instructions. Important symbols are `fmov.{s,d}`, `fsel`, `movgr2frh.w`, and under `.ifdef LA64`, `movgr2fr.d` / `movfr2gr.d`; it integrates both encoding and feature gating. Risk is conditional complexity across targets; study the `.ifdef LA64` split.
