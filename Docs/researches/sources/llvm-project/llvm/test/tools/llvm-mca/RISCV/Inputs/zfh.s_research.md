# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zfh.s

Source group: `group-007075-d52d72dc088d`
Grouped report: `Docs/researches/groups/group-007075-d52d72dc088d_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/Inputs/zfh.s`
- Purpose: input file for `Zfh` half-precision floating-point computational, compare, and classify instructions.
- Important symbols/configuration: covers arithmetic (`fadd.h` through fused multiply-add variants), comparisons (`feq.h/flt.h/fle.h`), and `fclass.h`.
- Dependencies: requires half-precision FP support in the consuming test.
- Integration role: reusable fixture for llvm-mca instruction support across the major `Zfh` computational groups.
- Risks: no load/store or conversion ops here; those are separated into `zfhmin.s`, so consumers need both files for broader coverage.
- Study notes: register naming intentionally mixes ABI names (`fa*`, `fs*`, `ft*`), which helps confirm assembler alias handling.
