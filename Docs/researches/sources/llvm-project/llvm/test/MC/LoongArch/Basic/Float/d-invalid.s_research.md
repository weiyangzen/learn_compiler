# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-invalid.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-invalid.s`
Negative test that `movgr2fr.d` and `movfr2gr.d` require LA64 and fail on `loongarch32`. It integrates as feature-gating diagnostic coverage for D-related move instructions. Risk is low.
