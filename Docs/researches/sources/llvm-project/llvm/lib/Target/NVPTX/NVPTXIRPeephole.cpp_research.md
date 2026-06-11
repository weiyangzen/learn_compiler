# Research: sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXIRPeephole.cpp

Source group: `group-006541-1753b6bdf8ba`
Grouped report: `Docs/researches/groups/group-006541-1753b6bdf8ba_research.md`

## `sources/llvm-project/llvm/lib/Target/NVPTX/NVPTXIRPeephole.cpp`
- Purpose: late IR peephole pass implementing FMA formation for float/double arithmetic under `allow-contract`.
- Important symbols/configuration: `tryFoldBinaryFMul`, `foldFMA`, `NVPTXIRPeephole`, `NVPTXIRPeepholePass`. Patterns cover `fadd/fsub` with one-use `fmul` operands and construct `llvm.fma`.
- Dependencies: LLVM IR instructions, `IRBuilder`, `Intrinsic::fma`, fast-math flag APIs.
- Integration role: runs just before instruction selection to expose target-friendly FMA forms without requiring earlier generic combines.
- Risks: only folds when `fmul` is single-use and has allow-contract; only float/double are handled; transformed flags are merged via a custom intersection/union combination that should be reviewed if FMF semantics change.
- Study notes: `fsub` cases create explicit `fneg` to preserve the correct algebraic form; the pass preserves CFG analyses in new PM mode.
