# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/f-conv.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/f-conv.s`
Single-precision conversion/rounding test covering `ffint.s.w`, `ftint.w.s`, `ftintr*`, and `frint.s`. It integrates as baseline conversion opcode coverage for the F extension. Risk is low; the main study point is the meaning of each rounding suffix.
