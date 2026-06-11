# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-conv.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-conv.s`
Covers double-precision FP conversion, rounding, and integer-format crossing ops. Important forms include `fcvt.s.d`, `fcvt.d.s`, `ffint.*`, `ftint.*`, `ftintr*`, and `frint.d`; it integrates as conversion opcode coverage for both LA32/LA64 where allowed. Risk is semantic density in suffixes (`rm/rp/rz/rne`); study rounding-mode families carefully.
