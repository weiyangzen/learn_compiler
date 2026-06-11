# Research: sources/llvm-project/llvm/lib/Transforms/Scalar/InferAlignment.cpp

Source group: `group-006674-a83a1ae2982a`
Grouped report: `Docs/researches/groups/group-006674-a83a1ae2982a_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Scalar/InferAlignment.cpp`

- **Purpose:** Strengthens alignment metadata/attributes for memory operations using preferred ABI alignment, known trailing-zero bits, and same-base-pointer propagation.
- **Important symbols/configuration:** Main worker is `tryToImproveAlign()`, parameterized by a callback that computes a better `Align`. `inferAlignment()` runs two passes: preferred alignment enforcement first, then inference from known bits and base-pointer relationships.
- **Key implementation pieces:**
  - Generic load/store handling via `getLoadStorePointerOperand`, `getLoadStoreAlignment`, `setLoadStoreAlignment`.
  - Canonical integer-mask simplifications: if `and (ptrtoint p), C` or `trunc (ptrtoint p)` is dominated by stronger proven alignment, the expression can collapse to `null` or the unmasked operand.
  - Intrinsic support is limited to `masked_load` / `masked_store` alignment attributes.
  - Base-pointer propagation keeps a per-basic-block `DenseMap<Value*, Align>` keyed by stripped base pointer and derives better alignments from constant offsets.
- **Dependencies/integration:** Uses `AssumptionCache`, `DominatorTree`, `ValueTracking::computeKnownBits`, `tryEnforceAlignment`, `DataLayout`, and `PatternMatch`. The pass returns `PreservedAnalyses::all()` because it only refines attributes/metadata and folds some local expressions.
- **Risks/constraints:** Propagation is only intra-basic-block, intentionally avoiding cross-block dominance complexity. Memory intrinsic handling is narrow. The ptrtoint/and/trunc folds rely on alignment implying zero low bits, so this file is partly an analysis pass and partly a small canonicalizer.
- **Study notes:** The ordering matters: first try to enforce preferred type alignment, then use that improved state to infer even stronger facts from known bits and same-base-pointer observations.
