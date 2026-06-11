# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-arith.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/d-arith.s`
LoongArch floating-point arithmetic encoding test for the `D` extension, with dual 32/64-bit target runs. Important symbols are double-precision arithmetic/multiply-add/min/max/classify/reciprocal ops like `fadd.d`, `fmadd.d`, `fmaxa.d`, `frsqrt.d`; note the comment that `D` implies `F`. Risk is low; this is straightforward opcode coverage, best studied as unary vs binary vs ternary FP ops.
