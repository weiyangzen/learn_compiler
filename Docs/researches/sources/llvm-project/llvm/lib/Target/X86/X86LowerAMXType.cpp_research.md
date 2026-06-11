# Research: sources/llvm-project/llvm/lib/Target/X86/X86LowerAMXType.cpp

Source group: `group-006626-3189ce9d0005`
Grouped report: `Docs/researches/groups/group-006626-3189ce9d0005_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86LowerAMXType.cpp`

- Purpose: lowers AMX type crossings and AMX-adjacent vector memory traffic. It turns `x86_amx`/vector casts plus ordinary load/store into `tileloadd64`/`tilestored64`, and falls back to explicit memory round-trips when direct combining is impossible.
- Important symbols: predicate helpers `isAMXCast`, `isAMXIntrinsic`, `containsAMXCode`; shape inference via `getShape()` and `getRowFromCol()`; three main transformers: `X86LowerAMXCast`, `X86LowerAMXType`, and `X86VolatileTileData`.
- `X86LowerAMXCast` handles cast simplification and rewrites patterns like load+`cast.vector.to.tile`, `cast.tile.to.vector`+store, `tilezero`, and some PHI webs with alternating A->B / B->A AMX casts. `X86LowerAMXType` handles remaining bitcasts by materializing allocas, stores, tile loads/stores, and reloads. `X86VolatileTileData` shortens AMX live ranges at backend `-O0` by forcing immediate tile stores and reload-before-use.
- Dependencies: `TargetLibraryInfo` is used for cleanup/DCE, `PatternMatch` and IR utilities drive recognition, and the pass relies on AMX intrinsics declared in `IntrinsicsX86.h`. It preserves CFG but not general scalar analyses.
- Integration role: `lowerAmxType()` orchestrates the whole pipeline: early exit if no AMX-producing instruction exists, then cast combining, full cast lowering, bitcast lowering, and optional volatility rewriting for fast register allocation scenarios.
- Risks: many policies are hard-coded, especially the 64-byte stride/stack layout and local shape-recovery logic. Several comments admit partial handling, such as PHI shape inference based on the first user chain only. When direct combination is not possible, the pass can introduce aggressive memory traffic and temporary allocas.
- Study notes: this file is the main bridge between generic IR vector form and AMX-only operations. The O0 volatility phase is a backend workaround: it is specifically trying to make AMX live ranges obvious to fast register allocation, not to improve generated code quality.
