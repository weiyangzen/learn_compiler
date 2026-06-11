# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/GenericOOO/floating-point.s

Source group: `group-007073-4e1bb451ef37`
Grouped report: `Docs/researches/groups/group-007073-4e1bb451ef37_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/GenericOOO/floating-point.s`
- Purpose: generic-ooo scheduling test for FP load/store, arithmetic, conversions, compares, classify, and visible `Zfa` instructions across half, single, and double precision.
- Important configuration: `# RUN` uses `-mattr=+rva23u64,+zfh -mcpu=generic-ooo`; the file includes `fadd/fsub/fmul/fdiv/fsqrt`, fused ops, `fcvt*`, moves, `fsgnj*`, `fli*`, `fminm/fmaxm`, `fround*`, `fcvtmod.w.d`, and `fltq/fleq/fgtq/fgeq`.
- Dependencies and integration: depends on generic-ooo `GenericOOOFloat` and `GenericOOOFMulDiv` resources and on assembler canonicalization reflected in CHECKs.
- Risks and study notes: checks show long-latency ops are `fdiv/fsqrt` and dominate `GenericOOOFMulDiv`; many other FP ops map to the plain float resource with `2` or `1` cycle latency. There is a visible inconsistency where the “Half-Precision” classify block still uses `fclass.s`, and `fgtq/fgeq` are canonicalized in CHECK output into reversed `fltq/fleq` forms.
