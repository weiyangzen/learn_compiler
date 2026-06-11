# Research: sources/llvm-project/llvm/lib/Target/X86/X86LowerAMXIntrinsics.cpp

Source group: `group-006626-3189ce9d0005`
Grouped report: `Docs/researches/groups/group-006626-3189ce9d0005_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86LowerAMXIntrinsics.cpp`

- Purpose: lowers selected AMX intrinsics into scalar IR loops so compilation can proceed without relying on AMX register allocation around shape-dependent intrinsics, especially at `-O0` / `optnone`.
- Important symbols: hidden option `enable-x86-scalar-amx`; class `X86LowerAMXIntrinsics`; helpers `createLoop()`, `createTileLoadStoreLoops<IsTileLoad>()`, `createTileDPLoops<IntrID>()`, `lowerTileLoadStore()`, `lowerTileDP()`, and `lowerTileZero()`.
- Lowered operations: tile load/store, tile zero, integer dot-product AMX intrinsics (`tdpbssd`, `tdpbsud`, `tdpbusd`, `tdpbuud`) and `tdpbf16ps`. The pass rewrites AMX values as `<256 x i32>` element updates via nested row/column/inner loops and recreates `x86_amx` with a `bitcast` at the end when needed.
- Dependencies: `DomTreeUpdater` and `LoopInfo` are updated as blocks are split and loops are synthesized; `IRBuilder`, `PatternMatch`, `SplitBlock`, and profiling metadata helpers are heavily used.
- Integration role: both PM styles are implemented. Visible gating is stricter than the file header suggests: the pass runs only when `enable-x86-scalar-amx` is set and the function is `optnone` or the codegen opt level is `None`.
- Risks: the implementation is intentionally specialized. It assumes AMX data is represented as `bitcast` of `<256 x i32>`, hard-codes 16-lane row indexing and dword-based shape conversions, and asserts that several operands are exactly `v256i32`. It is a correctness-oriented fallback, not a performance path.
- Study notes: `createLoop()` also maintains dominance/loop metadata and tries to attach plausible branch weights. The `tdpbf16ps` lowering path reconstructs BF16-packed operands by shuffling 16-bit halves into `float` pairs before doing `fmul`/reduction.
