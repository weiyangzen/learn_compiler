# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchFloat64InstrInfo.td

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchFloat64InstrInfo.td`
Double-precision counterpart to the f32 file, gated by `HasBasicD` and further split by `IsLA32`/`IsLA64`. It defines the f64 instruction set (`FADD_D`, `FCMP_*_D`, `FCVT_*`, `MOVGR2FR_D`, `MOVFR2GR_D`, `FSEL_xD`, loads/stores), LA32-specific codegen-only helpers and pair-move pseudos (`BuildPairF64Pseudo`, `SplitPairF64Pseudo`), and the corresponding DAG patterns for arithmetic, comparisons, constants, conversion, and reciprocal/approximate-reciprocal ops. Study note: this file is where the soft-float/LA32D edge cases and 64-bit FP register-transfer asymmetries become visible.
