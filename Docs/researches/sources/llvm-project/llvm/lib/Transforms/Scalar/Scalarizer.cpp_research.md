# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/Scalarizer.cpp

Source group: `group-006684-8bc89d7e70d8`
Grouped report: `Docs/researches/groups/group-006684-8bc89d7e70d8_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/Scalarizer.cpp`
Purpose: general vector scalarization pass that rewrites vector operations into scalars or smaller fixed vectors to expose scalar optimization opportunities or retarget wide vectors to smaller legal widths.

Important symbols/configuration:
- `VectorSplit`: core split description (`NumPacked`, `NumFragments`, `SplitTy`, optional `RemainderTy`).
- `Scatterer`: lazy lane/fragment extractor with caching for vector values and vector-pointer bases.
- `ScalarizerVisitor`: `InstVisitor` implementation with handlers for arithmetic, compares, casts, GEPs, insertelement/extractelement, shuffles, PHIs, loads/stores, intrinsics, freeze.
- `getVectorSplit`: decides whether to fully scalarize or fragment into smaller vectors based on `ScalarizeMinBits`, pointer element types, and vector width.
- `getVectorLayout`: load/store splitting helper carrying per-fragment alignment.
- `splitCall`: handles only trivially scalarizable LLVM intrinsics, including struct-of-fixed-vector returns.
- `finish`: reconstructs full vectors/structs if remaining users still need vector form, then deletes dead scalarized instructions.

Dependencies:
- Requires `DominatorTree` to avoid bad behavior on unreachable blocks and to place scattered forms safely.
- Uses `TargetTransformInfo` mainly for intrinsic scalarization queries such as overload positions and scalar/vector operand conventions.
- Uses `RecursivelyDeleteTriviallyDeadInstructionsPermissive` for cleanup after deferred replacement.
- IRBuilder plus `VectorUtils`/intrinsic helpers drive most rebuilding.

Integration role:
- This is a broad scalar canonicalization pass over fixed vectors, not just masked memory. It can either fully scalarize or split into sub-vectors depending on `ScalarizeMinBits`.
- Options influence behavior materially: `ScalarizeVariableInsertExtract`, `ScalarizeLoadStore`, `ScalarizeMinBits`.
- Preserves dominator tree in both legacy and new PM paths.

Risks:
- The split logic is intentionally conservative when operand/result fragment shapes differ; non-default `ScalarizeMinBits` can cause many bailouts.
- Variable `insertelement` / `extractelement` are only scalarized when fully scalarized (`NumPacked == 1`), otherwise semantics/cost get too messy.
- `visitBitCastInst` has several size-ratio cases; odd bitwidth relationships or remainder fragments are rejected.
- Metadata transfer is selective; only a whitelist is copied, so debugging alias/optimization behavior depends on that filter.
- Load/store scalarization only handles simple memory ops.

Study notes:
- The pass architecture is “scatter now, gather later”: create fragment IR eagerly, defer final vector reconstruction until `finish`.
- `Scatterer` contains an optimization for walking back `InsertElementInst` chains and caching previously seen scalar lanes.
- Struct-return intrinsic handling is specialized: `isStructOfMatchingFixedVectors` plus `visitExtractValueInst` and `finish` support intrinsics like multi-vector returns without scalarizing arbitrary structs.
