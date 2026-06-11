# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZfa.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZfa.td`
- Purpose: defines `Zfa` extra floating-point instructions and lowering patterns across `f16/f32/f64/f128` where available.
- Important symbols/configuration: SDNode `riscv_fli`; asm operands `loadfpimm` and `rtzarg`; instruction templates `FPFLI_r`, `FPUnaryOp_r_rtz`; instructions `FLI_*`, `FMINM/FMAXM_*`, `FROUND/FROUNDNX_*`, `FLTQ/FLEQ_*`, `FCVTMOD_W_D`, `FMVH/FMVP` pair-move helpers.
- Dependencies: tied to floating-point register classes and standard FP templates (`FPALU_rr`, `FPCmp_rr`, `FPUnaryOp_r_frm`), with predicates for `Zfa` plus `D/Q/Zfh`.
- Integration role: covers both user-visible mnemonics/aliases (`fgtq.*`, `fgeq.*`) and ISel patterns for constant materialization, minimum/maximum semantics, rounding builtins, strict comparisons, and RV32/RV64 move/build-pair helpers.
- Risks: FP exception behavior differs per op (`mayRaiseFPException` toggles matter), and rounding-mode handling is encoded both in instruction defs and patterns. `loadfpimm` validity is parser-driven, so assembler behavior is central.
- Study notes: the most important split is between FLI constant materialization and FROUND comparison lowering. The latter encodes semantic choices for `nearbyint`, `frint`, and strict setcc.
