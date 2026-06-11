# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-memory.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-memory.s`
Double-precision FP load/store and indexed memory encoding test. Important instructions are `fld.s`, `fld.d`, `fst.d`, `fldx.d`, and `fstx.d`; it integrates as memory-op coverage for FP register classes. Risk is low, but note the mix of scalar-single and double ops under the D umbrella.
