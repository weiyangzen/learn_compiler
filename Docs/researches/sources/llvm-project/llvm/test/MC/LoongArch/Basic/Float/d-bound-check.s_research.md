# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-bound-check.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-bound-check.s`
Tests double-precision boundary-check memory ops such as `fldgt.d`, `fldle.d`, `fstgt.d`, and `fstle.d`. It integrates as feature-specific encoding coverage for the memory-check instruction subset. Risk is small because only a few forms are covered.
